# Ejecución

## Herramienta

Se usó **k6** (Grafana k6), una herramienta de pruebas de carga orientada a
línea de comandos, con scripts de prueba escritos en JavaScript. Se eligió
sobre JMeter/Gatling por su facilidad para versionar los scripts como código
y su reporte de métricas directo en consola y en JSON.

## Paso 1 — Levantar el servicio bajo prueba

Antes de cualquier corrida de k6, el servicio debe estar arriba y respondiendo:

```bash
cd registraduria
mvn -DskipTests spring-boot:run
```

Verificación de salud del servicio:

```bash
curl http://localhost:8080/actuator/health
# {"status":"UP", ...}
```

## Paso 2 — Ejecutar cada escenario

Desde la raíz del repositorio (no desde `registraduria/`), un comando por
escenario, cambiando únicamente `SCENARIO`:

```bash
k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=baseline perf/scripts/register_person_k6.js
k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=load     perf/scripts/register_person_k6.js
k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=stress   perf/scripts/register_person_k6.js
k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=spike    perf/scripts/register_person_k6.js
```

**El servicio se reinició entre cada corrida** para evitar que los `id` ya
registrados en H2 contaminaran la métrica de error con respuestas
`DUPLICATED` en vez de `VALID`.

## Paso 3 — Resultados

Cada corrida escribe su resumen en:

perf/results/summary-<escenario>.json


Estos archivos JSON (no los volcados detallados con `-o json=`, que generan
cientos de MB por corrida) son los que se versionaron en el repositorio y los
que respaldan el análisis de la sección [Resultados](Resultados).

## Corrida adicional: validación del fix (HikariCP)

Tras detectar el defecto PERF-01 en el escenario spike (ver
[Resultados](Resultados)), se agregó un pool de conexiones HikariCP al
servicio y se repitió **exactamente el mismo escenario spike**, sin cambiar
ningún parámetro de k6, para aislar el efecto del cambio:

```bash
k6 run --env BASE_URL=http://localhost:8080 --env SCENARIO=spike perf/scripts/register_person_k6.js
```

Comparar el resultado de esta corrida contra la corrida original de spike es
lo que permite afirmar, con evidencia y no solo con intuición, que el pool de
conexiones fue la causa raíz y no una coincidencia.
