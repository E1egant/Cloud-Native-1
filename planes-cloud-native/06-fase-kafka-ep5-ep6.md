# Fase Kafka (EP5 encargo / EP6 presentación)

## Diseño
- `shipments.events` (3 particiones, 3 réplicas, `delete`, 7 días, key = shipmentId): lo publica shipments; lo consumen los grupos `report` y `audit`.
- `audit.timeline` (3/3, `compact,delete`, 30 días, key = eventId): lo publica shipments; lo consume `audit`.
- DLT por consumidor (3/3, `delete`, 14 días): `<tópico>.<grupo>.DLT`.
- Mismo `eventId` en ambos tópicos: auditoría es idempotente.

## Estado 2026-12-02
Pasos 1 a 8 hechos, subidos a GitHub y desplegados (EC2 con 3 ZooKeeper, 3 brokers, Kafka UI y 8 servicios; ruta `/api/kafka/{proxy+}` en API Gateway; puerto 8090; frontend nuevo en S3). Prueba de punta a punta en la nube con login real: OK (envío hasta DELIVERED, auditoría, reportería, Kafka sin lag y DLT vacías, colas RabbitMQ consumidas). CI en verde en todos los repos.

## Pasos
1. Contrato `contratos/kafka.md`.
2. `shipments`: productores tipados (JsonSerializer, acks=all, idempotencia), `NewTopic`, actor.
3. `audit` y `report`: consumidores tipados, validación, reintentos, DLT, concurrencia 3. `report` reconstruye KPIs releyendo el tópico.
4. `ms-rutaexpress-kafka-admin` (puerto 8086): tópicos, configs, particiones, brokers, consumer groups con lag.
5. `bff`: proxy `/api/kafka` (rol Admin).
6. `infra`: `kafka/compose.yml` (3 ZooKeeper, 3 brokers, Kafka UI), `mq/compose.yml`, compose de apps, API Gateway.
7. Pendientes: rol `Cliente`, reserva de capacidad al aceptar.
8. `frontend`: reportería en tiempo casi real y auditoría con actor.
9. Prueba end to end local, guion de presentación, revisión contra rúbrica.

Push y despliegue en AWS: solo con confirmación.
