# Despliegue en AWS (3 máquinas)

| EC2 | Tipo | Corre |
|---|---|---|
| `rutaexpress-backend` | t2.large | BFF y 7 servicios (`~/app/run-all.sh`, servicio systemd `rutaexpress`) |
| `rutaexpress-rabbit` | t3.medium | `docker compose -f mq/compose.yml` (2 nodos) |
| `rutaexpress-kafka` | t3.large | `docker compose --env-file .env -f kafka/compose.yml` (3 ZooKeeper, 3 brokers, Kafka UI) |

- Las tres tienen IP elástica. Las dos de mensajería clonan `infra` en `~/infra`.
- La aplicación usa las IP privadas: `RABBITMQ_HOST` y `KAFKA_BOOTSTRAP` (puertos 9092-9094). En Kafka, `KAFKA_PUBLIC_HOST` es su IP privada.
- Grupos de seguridad: AMQP, API de administración y Kafka solo desde el grupo de la aplicación; consolas (15672-15673, 8090) y SSH de mensajería solo desde la IP de quien presenta.
- La clave de Kafka UI está en `~/infra/.env` del servidor; no se versiona.
- Los datos de los servicios son en memoria: crear los envíos de prueba después de encender.
