# Resultados

## Resumen por escenario (antes del fix)

| Escenario | VUs       | Throughput   | p95      | p90      | Máx      | Errores | Total peticiones | SLO |
|-----------|-----------|--------------|----------|----------|----------|---------|-------------------|-----|
| Baseline  | 20        | 13,242 req/s | 2.84 ms  | —        | —        | 0%      | 3,972,549         | ✅ cumple todos |
| Carga     | 0→200     | 14,974 req/s | 17.58 ms | 13.57 ms | 861 ms   | 0.002% (222) | 12,578,320   | ✅ cumple todos |
| Estrés    | 200→600   | 13,120 req/s | 53.52 ms | 40.92 ms | 872 ms   | 0.001% (76)  | —            | ✅ cumple todos |
| Spike     | 50→300    | 2,835 req/s  | 25.2 ms  | —        | —        | **39.7% (270,054 de 680,453)** | 680,453 | ❌ **falla error rate** |

## Lectura de cada escenario

**Baseline** confirma el punto de partida: con 20 VUs el sistema responde en
milisegundos de un solo dígito y sin ningún error. Es el número contra el que
se compara todo lo demás.

**Carga** muestra que, incluso subiendo a 200 usuarios concurrentes
sostenidos por 10 minutos, el sistema se mantiene dentro del SLO con
comodidad (p95 de 17.58 ms contra un objetivo de 300 ms) y con una tasa de
error prácticamente nula. El máximo de 861 ms es puntual, no un patrón, y no
afecta el p95 ni el p99.

**Estrés** es el escenario más revelador *dentro de lo esperado*: al subir de
200 a 600 VUs, el throughput **no sube** — se queda prácticamente en el mismo
nivel que baseline (13,120 vs. 13,242 req/s). En un modelo cerrado (ver
[Modelos de carga](Modelos-de-carga)) esto es la firma clara de **saturación**:
el sistema llegó a su techo de capacidad y, aunque se le siga enviando más
concurrencia, no logra procesar más peticiones por segundo — solo tarda más
en cada una (p95 sube a 53.52 ms). Aun así, el error rate se mantuvo bajo
control (0.001%), así que el sistema se satura mal *en throughput* pero no se
rompe.

**Spike** es donde aparece el defecto real. Un salto abrupto de 50 a 300 VUs
en un solo minuto produjo:

- Throughput que **cae** a 2,835 req/s (muy por debajo de baseline con menos
  de la mitad de los VUs del pico de carga)
- **39.7% de las peticiones fallaron** — muy por encima del 1% del SLO
- La latencia (p95 de 25.2 ms) en realidad se ve "bien", lo cual es engañoso:
  el problema no fue que las peticiones tardaran, fue que **el sistema las
  rechazó** antes de poder atenderlas.

## Diagnóstico: defecto PERF-01

**Causa raíz.** `RegistryRepository.getConnection()` abría una conexión JDBC
nueva con `DriverManager.getConnection()` en **cada operación**, sin usar
ningún pool. Como `registerVoter` ejecuta dos operaciones por petición
(`existsById` y `save`), cada request al endpoint abría **dos conexiones
nuevas**. Con una rampa de 50 a 300 VUs en 60 segundos, eso significa cientos
de conexiones abriéndose y cerrándose por segundo, y H2 simplemente no dio
abasto.

**Por qué no se detectó antes.** Este defecto es invisible a pruebas
unitarias (un solo hilo, una sola conexión funciona perfecto) y a pruebas de
integración (tampoco hay concurrencia real). Solo se manifiesta bajo
concurrencia alta y, específicamente, bajo un **cambio brusco** de esa
concurrencia — de hecho, ni baseline ni carga ni estrés (que suben de forma
gradual) lo dispararon con la misma intensidad; fue la velocidad del cambio
en spike la que lo expuso.

**Corrección.** Se agregó **HikariCP** como pool de conexiones
(`maxPoolSize=20`, `minIdle=5`), reutilizando conexiones en lugar de
crearlas y destruirlas en cada request.

## Resultado tras el fix

Se repitió exactamente el mismo escenario spike (50→300 VUs en 1 minuto),
sin cambiar ningún parámetro de la prueba:

| Métrica            | Sin pool      | Con HikariCP  | Cambio      |
|---------------------|---------------|---------------|-------------|
| Throughput          | 2,835 req/s   | 16,726 req/s  | **+490%**   |
| p95                 | 25.2 ms       | 16.4 ms       | **-35%**    |
| Tasa de error       | 39.7%         | 0%            | **-100%**   |
| Total peticiones    | 680,453       | 4,014,220     | —           |

Con el pool de conexiones, el mismo pico de tráfico que antes tumbaba 4 de
cada 10 peticiones ahora se procesa **sin ningún error** y con throughput
casi 6 veces mayor. Esto confirma que la causa raíz era, en efecto, la
gestión de conexiones y no otro factor (código de negocio, hardware, red).

## Tabla comparativa completa

| Escenario         | VUs        | p95      | Errores | SLOs        |
|--------------------|-----------|----------|---------|-------------|
| Baseline           | 20        | 2.84 ms  | 0%      | ✅ todos    |
| Carga              | 200       | 17.58 ms | 0.002%  | ✅ todos    |
| Estrés             | 600       | 53.52 ms | 0.001%  | ✅ todos    |
| Spike sin pool     | 50→300    | 25.2 ms  | 39.7%   | ❌ errores  |
| Spike con pool     | 50→300    | 16.4 ms  | 0%      | ✅ todos    |
