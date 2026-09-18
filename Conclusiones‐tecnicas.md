# Conclusiones técnicas

## Hallazgos principales

1. **El sistema es rápido cuando no hay presión, pero eso no dice nada sobre
   su comportamiento bajo carga real.** Baseline (2.84 ms de p95) por sí solo
   habría sido una evaluación completamente engañosa del servicio.

2. **El throughput deja de escalar mucho antes de que aparezcan errores.**
   El escenario de estrés mostró que, al triplicar los VUs (200→600), el
   throughput se mantuvo estancado en vez de crecer — una señal de
   saturación que precede a la falla, no que la reemplaza. Un sistema en
   producción que muestre este patrón está a un paso de un incidente, aunque
   sus métricas de error todavía se vean sanas.

3. **La velocidad del cambio de carga importa tanto como su magnitud.** El
   defecto crítico del taller (PERF-01) no apareció en estrés, que llegó a
   600 VUs — el doble del pico de spike (300 VUs). Apareció en spike,
   porque la carga subió **6 veces más rápido**. Esto es contraintuitivo si
   solo se piensa en "cuántos usuarios", y es la razón por la que un plan de
   pruebas de carga necesita escenarios con distintas *formas* de rampa, no
   solo distintos niveles de VUs.

4. **Un defecto de concurrencia puede ser invisible en todo el resto del
   ciclo de pruebas.** PERF-01 no lo detectan pruebas unitarias ni de
   integración — ambas corren con una sola conexión a la vez y funcionan
   perfectamente. Solo una prueba de carga con concurrencia real y un cambio
   abrupto lo expuso.

## Trade-offs identificados

- **Modelo cerrado vs. abierto**: todos los escenarios de este taller usan
  modelo cerrado, lo cual es más simple de configurar pero **oculta** parte
  de la degradación real — en un modelo abierto, la saturación observada en
  estrés se habría traducido en una cola creciente y una tasa de error
  mucho más visible, en vez de un techo "silencioso" de throughput.

- **Tamaño del pool de conexiones**: un pool más grande (`maxPoolSize`
  mayor a 20) probablemente sostendría picos aún mayores, pero a costa de
  más memoria reservada y más presión sobre la base de datos si varias
  instancias del servicio comparten la misma base. El valor elegido
  (20/5) es un punto de partida razonable para el volumen de este taller,
  no un óptimo verificado exhaustivamente.

- **Ambiente local vs. producción**: los números absolutos de throughput
  (miles de req/s) son artificialmente altos por no haber red real ni una
  base de datos externa. El valor del análisis está en la **comparación
  relativa** entre escenarios y en el patrón de degradación, no en que estos
  números se puedan extrapolar directamente a producción.

## Qué no se puede concluir con esta evidencia

- No se aisló si el límite observado en estrés (13,120 req/s estancado) es
  un límite de H2, de la JVM, del hardware local, o una combinación — eso
  requeriría observabilidad adicional (CPU, hilos, GC) correlacionada con
  cada escenario, lo cual queda como trabajo pendiente.
- No se probó el comportamiento con `soak` (carga sostenida por horas), así
  que no hay evidencia sobre fugas de memoria o degradación a largo plazo,
  solo sobre reacción a corto plazo.