# API ms-rutaexpress-shipments (puerto 8081)

Contrato **implementado** (fuente: `ms-rutaexpress-shipments`). Diferencias con el caso: ver `diferencias-con-el-caso.md`.

| Método | Ruta | Cuerpo | Respuesta |
|---|---|---|---|
| GET | `/api/shipments` | — | `[ShipmentResponse]` |
| GET | `/api/shipments/{id}` | — | `ShipmentResponse` |
| POST | `/api/shipments` | `ShipmentRequest` | `ShipmentResponse` (estado `CREATED`) |
| PATCH | `/api/shipments/{id}/status` | `{ "status": "ASSIGNED" }` | `ShipmentResponse` |

```
ShipmentRequest  { origin, destination, courierId, serviceType, recipient: RecipientDto, packageInfo: PackageDto }
ShipmentResponse { id, trackingNumber, origin, destination, courierId, serviceType, status, recipient, packageInfo, createdAt, updatedAt }
RecipientDto     { name, phone, email, address }
PackageDto       { weightKg, volumeM3, description }
```

`serviceType` es el nombre del servicio del catálogo solicitado (por ejemplo `Express`, `Estándar`, `Económico`).
Es opcional en `POST` por compatibilidad: si falta o viene vacío se guarda `Estándar`. Se propaga en el
`ShipmentEvent` para que reportería pueda rankear los servicios más solicitados.

## Estados (`ShipmentStatus`)

`CREATED → ASSIGNED → PICKED_UP → IN_TRANSIT → DELIVERED`; `CANCELLED` desde `CREATED`/`ASSIGNED`; `FAILED` desde `PICKED_UP`/`IN_TRANSIT`. Estados finales: `DELIVERED`, `CANCELLED`, `FAILED`. Transición inválida → error.

Cada cambio publica un `ShipmentEvent` a Kafka y una notificación a RabbitMQ (ver `kafka.md`, `rabbitmq.md`).

Seguridad (perfil `secure`): POST → Operador, Admin; PATCH status → Operador, Bodega, Admin; resto autenticado.

## Rol Cliente y capacidad (2026-12-02)

- `POST` admite también `Cliente`; `GET` devuelve a un `Cliente` solo los envíos que creó (404 para ajenos).
- Al pasar a `ASSIGNED` reserva capacidad en catalog con el primer vehículo disponible y guarda su id en `courierId`. Sin capacidad: 409. Catalog caído: 502.
