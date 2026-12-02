# API ms-rutaexpress-kafka-admin (puerto 8086)

Perfil `secure`: JWT y rol `Admin`. Expuesto por BFF y API Gateway en `/api/kafka/**`.

| Método | Ruta | Cuerpo | Respuesta |
|---|---|---|---|
| GET | `/api/kafka/cluster` | — | brokers y controlador |
| GET | `/api/kafka/topics` | — | `[nombre]` |
| GET | `/api/kafka/topics/{topic}` | — | particiones (líder, réplicas, ISR, offsets) y configuración |
| POST | `/api/kafka/topics` | `{ name, partitions, replicas, configs }` | 201 |
| PUT | `/api/kafka/topics/{topic}/configs` | `{ "retention.ms": "86400000" }` (valor `null` restaura el default) | 204 |
| PUT | `/api/kafka/topics/{topic}/partitions` | `{ "partitions": 6 }` (solo aumentar) | 204 |
| DELETE | `/api/kafka/topics/{topic}` | — | 204 |
| GET | `/api/kafka/groups` | — | `[groupId]` |
| GET | `/api/kafka/groups/{group}` | — | estado, miembros con particiones, offsets y lag |
| POST | `/api/kafka/groups/{group}/reset` | `{ "topic", "to": "earliest" \| "latest" }` (grupo sin miembros activos) | 204 |
| DELETE | `/api/kafka/groups/{group}` | — | 204 |

Configuraciones permitidas: `retention.ms`, `retention.bytes`, `cleanup.policy`, `min.insync.replicas`, `segment.ms`, `max.message.bytes`, `delete.retention.ms`, `min.cleanable.dirty.ratio`.

Errores JSON: 400 validación, 404 no existe, 409 ya existe o grupo activo, 502 Kafka no disponible.
