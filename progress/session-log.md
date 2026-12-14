# Session log · RetailOps 360

Registro append-only. No se reescribe el pasado; se añade una línea por sesión.

| Fecha | Día | Estado | Entregable / evidencia | Confianza 1–5 | Notas |
|---|---:|---|---|---:|---|
| 2026-11-20 | 01–03 | Completado en el cuaderno anterior | Mapa mental, OneLake, capacity y gobierno | — | Se conserva como base; esta edición HTML retoma en el Día 04. |
| 2026-11-20 | 04 | Material generado; sesión pendiente | Lección, laboratorio y solución HTML | — | Construir `pl_ingest_batch`, documentar un run exitoso y uno fallido. |
| 2026-11-24 | 05 | Material generado; sesión pendiente | Lección, laboratorio y solución HTML | — | Incremental con watermark/CDC, idempotencia, Copy job y conectividad. No dictar hasta cerrar el Día 04. |
| 2026-11-30 | 06 | Material generado; sesión pendiente | Lección, laboratorio y solución HTML | — | Dataflow Gen2, folding, staging, Replace/fixed schema, incremental refresh y decisión vs notebook/T-SQL. No dictar hasta cerrar los Días 04 y 05. |
| 2026-12-10 | 07 | Material generado; sesión pendiente | Lección, laboratorio y solución HTML | — | Runtime 2.0, parameter cell, identidad de ejecución, NotebookUtils, environments Full/Quick, pools/autoscale, schemas y SJD. No dictar hasta cerrar los Días 04–06. |
| 2026-12-10 | 08 | Material generado; sesión pendiente | Lección, laboratorio y solución HTML | — | Metadata-driven con Lookup/ForEach/Invoke, schedules y event triggers, concurrencia, retry selectivo, failure gate e idempotencia. No dictar hasta cerrar los Días 04–07. |
| 2026-12-11 | 09 | Material generado; sesión pendiente | Lección, laboratorio y solución HTML | — | Medallion como contratos, grain, star schema, reconciliación, schemas, tamaño de archivo, clustering vs partición, V-Order, OPTIMIZE/VACUUM y runbook de tabla degradada. No dictar hasta cerrar los Días 04–08. |
| 2026-12-14 | 10 | Material generado; sesión pendiente | Lección, laboratorio y solución HTML | — | PySpark de producción: dedup determinista, MERGE idempotente, ledger de lote, SCD2, datos tardíos con restatement, cuarentena, quality gates y evolución de schema. No dictar hasta cerrar los Días 04–09. |
| 2026-12-14 | 11 | Material generado; sesión pendiente | Lección, laboratorio y solución HTML | — | Performance Spark: línea base, Spark UI/Advisor, plan, AQE, skew/shuffle, salting, Native Execution Engine, V-Order, liquid clustering, OPTIMIZE/VACUUM, costo y benchmark antes/después. No dictar hasta cerrar los Días 04–10. |

## Puntos débiles abiertos

| Fecha | Concepto | Qué falló | Causa raíz | Remedio | Revisar el |
|---|---|---|---|---|---|
| — | — | — | — | — | — |

## Próxima acción

Dictar el Día 04 desde `lessons/dia-04-data-factory-pipelines-i.html`, ejecutar el laboratorio y cerrar el entregable. Después dictar el Día 05 desde `lessons/dia-05-ingesta-incremental.html`, el Día 06 desde `lessons/dia-06-dataflow-gen2.html`, el Día 07 desde `lessons/dia-07-spark-notebooks-entornos.html`, el Día 08 desde `lessons/dia-08-orquestacion-senior.html`, el Día 09 desde `lessons/dia-09-modelado-lakehouse.html`, el Día 10 desde `lessons/dia-10-pyspark-produccion.html` y el Día 11 desde `lessons/dia-11-performance-spark.html`, cerrando cada entregable antes de avanzar. El Día 12 no debe generarse hasta cerrar el Día 11.
