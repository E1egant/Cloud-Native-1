# Contrato Kafka

## Plataforma

3 ZooKeeper + 3 brokers + Kafka UI (`infra/kafka/compose.yml`). Variable `KAFKA_BOOTSTRAP` (en la red Docker: `kafka1:29092,kafka2:29092,kafka3:29092`). Auto-creación de tópicos desactivada.

## Tópicos

| Tópico | Particiones | Réplicas | `cleanup.policy` | Retención | `min.insync.replicas` | Key | Produce | Consume (grupo) |
|---|---|---|---|---|---|---|---|---|
| `shipments.events` | 3 | 3 | `delete` | 7 días | 2 | `shipmentId` | shipments | report (`report`), audit (`audit`) |
| `audit.timeline` | 3 | 3 | `compact,delete` | 30 días | 2 | `eventId` | shipments | audit (`audit-timeline`) |
| `shipments.events.report.DLT` | 3 | 3 | `delete` | 14 días | 2 | original | report | operación |
| `shipments.events.audit.DLT` | 3 | 3 | `delete` | 14 días | 2 | original | audit | operación |
| `audit.timeline.audit.DLT` | 3 | 3 | `delete` | 14 días | 2 | original | audit | operación |

- Key `shipmentId`: los eventos de un envío caen en la misma partición y mantienen el orden.
- Key `eventId` en `audit.timeline`: la compactación solo elimina reenvíos del mismo evento, no el historial.

## Eventos (JSON, sin headers de tipo, fechas ISO-8601)

`ShipmentEvent` (`shipments.events`):

```
{ eventId, eventType, schemaVersion, shipmentId, trackingNumber, status, previousStatus,
  actor, origin, destination, serviceType, occurredAt }
```

`serviceType` es el servicio solicitado del catálogo (`Express`, `Estándar`, `Económico`, ...).
Los eventos antiguos sin este campo se siguen aceptando (`null`).

`AuditEvent` (`audit.timeline`):

```
{ eventId, eventType, shipmentId, trackingNumber, status, previousStatus, actor, source, occurredAt }
```

`eventType`: `SHIPMENT_CREATED` | `SHIPMENT_STATUS_CHANGED`. Obligatorios: `eventId`, `shipmentId`, `status`, `occurredAt`. Ambos eventos de un mismo cambio comparten `eventId`.

## Productor (shipments)

`JsonSerializer`, `acks=all`, idempotente, compresión `lz4`. Publica después del commit de la BD. Si Kafka no responde (máx. 3 s) se registra el error y la operación HTTP no falla.

## Consumidores

- `ErrorHandlingDeserializer` + `JsonDeserializer`, commit por registro, concurrencia 3 (una por partición).
- Error transitorio: 3 reintentos con backoff 1 s, 2 s, 4 s; luego DLT.
- JSON mal formado o payload inválido: DLT sin reintentos.
- Idempotencia por `eventId`.
- `report` guarda los KPIs en memoria y relee el tópico desde el inicio al arrancar (limitado por la retención). Los registros inválidos aún retenidos se vuelven a copiar a su DLT.

## Administración

`ms-rutaexpress-kafka-admin` (puerto 8086, `/api/kafka/**`, rol `Admin`): ver `api-kafka-admin.md`.
