# Estado: ms-rutaexpress-report

**Responsable:** Lucas Alcaino · **Actualizado:** 2026-09-24

## Hecho
Consumidor Kafka (dual `shipment-events` + `shipments.events`). `GET /api/reports/kpis?range=`, `/hourly`, `/leadtime`, `/top-services?range=&limit=`. Repo independiente. 18 pruebas verdes. Audience validada (T2). `Dockerfile` y CI propios.

## Falta
Kafka del caso (3 brokers) en infra; que shipments migre a `shipments.events` (Diego).

## Bloqueos / necesita de otros
Tareas detalladas y criterios de "hecho": `tareas/lucas-alcaino.md`.

## 2026-12-02 (EP5, subido a GitHub)

(cambios de Diego) Consumidor tipado, reintentos, DLT, relectura al arrancar y `activeByStatus`.
