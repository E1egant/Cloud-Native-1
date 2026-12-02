# Cómo probar Kafka (EP5 / EP6)

Todos los repos clonados como hermanos. Desde `infra/`:

```bash
cp .env.example .env     # definir KAFKA_UI_PASSWORD
docker compose --env-file .env -f docker-compose.base.yml -f docker-compose.apps.yml up -d --build \
  shipments catalog notify report audit kafka-admin rabbit-admin bff
```

Kafka UI: http://localhost:8090. Los servicios corren sin JWT en este modo.

| Prueba | Comando | Resultado esperado |
|---|---|---|
| Tópicos 3×3 | `./kafka/admin.sh describe shipments.events` | 3 particiones, 3 réplicas, ISR 3 |
| Producir | `curl -X POST localhost:8081/api/shipments -H 'Content-Type: application/json' -d '{"origin":"Santiago","destination":"Talca","recipient":{"name":"Ana","email":"ana@example.com"},"packageInfo":{"weightKg":2,"volumeM3":0}}'` | 201 |
| Cambiar estado | `curl -X PATCH localhost:8081/api/shipments/1/status -H 'Content-Type: application/json' -d '{"status":"ASSIGNED"}'` | 200 y capacidad reservada |
| KPIs | `curl localhost:8084/api/reports/kpis` | contadores actualizados |
| Auditoría | `curl 'localhost:8085/api/audit?shipmentId=1'` | un registro por cambio |
| Mensaje inválido | `echo 'no-es-json' \| docker exec -i kafka1 kafka-console-producer --bootstrap-server kafka1:29092 --topic shipments.events` | aparece en `shipments.events.report.DLT` y `.audit.DLT` |
| Lag | `./kafka/admin.sh lag report` | LAG 0 |
| Acumular lag | `docker stop rutaexpress-report-1`, crear envíos, `./kafka/admin.sh lag report`, `docker start rutaexpress-report-1` | el lag sube y vuelve a 0 |
| Caída de broker | `docker stop kafka2`, crear envíos, `./kafka/admin.sh describe shipments.events` | 201, ISR 2; `docker start kafka2` |
| Administración | `curl localhost:8086/api/kafka/topics/shipments.events` y `/api/kafka/groups/report` | particiones, configs, offsets y lag |

Detener todo: `docker compose --env-file .env -f docker-compose.base.yml -f docker-compose.apps.yml stop`.
