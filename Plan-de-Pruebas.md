# Modelos de carga

Antes de interpretar cualquier número, es necesario entender **cómo se generó
la carga**: no todas las formas de "simular tráfico" miden lo mismo.

## VUs vs. RPS

- **VUs (Virtual Users / usuarios virtuales)**: número de usuarios simulados
  que la herramienta mantiene activos al mismo tiempo, cada uno ejecutando el
  flujo de prueba (en este caso, un `POST /register`) de forma repetida.
- **RPS (Requests Per Second / peticiones por segundo)**: la tasa de
  peticiones que efectivamente llega al servidor, independientemente de
  cuántos VUs la generen.

La relación entre ambos **no es fija**: depende de qué tan rápido responde el
sistema. Si el sistema responde en 3 ms, 20 VUs pueden generar miles de
peticiones por segundo (como se ve en el escenario baseline). Si el sistema
se satura y empieza a tardar 800 ms en responder, esos mismos VUs generan
muchas menos peticiones por segundo, aunque el número de VUs no haya
cambiado.

## Modelo cerrado (closed) vs. modelo abierto (open)

Todos los escenarios de este taller usan un **modelo cerrado**: se fija el
número de VUs, y cada VU espera a que su petición anterior termine antes de
enviar la siguiente.

| | Modelo cerrado | Modelo abierto |
|---|---|---|
| Qué se controla | Número de usuarios concurrentes (VUs) | Tasa de llegada (RPS) |
| Qué varía | El throughput resultante | La cola de espera |
| Comportamiento bajo saturación | El throughput **baja** cuando el sistema se degrada — cada VU tarda más y por tanto genera menos peticiones | La cola **crece** — el sistema recibe la misma presión sin importar qué tan lento responda |
| Qué tan realista es | Representa bien apps donde el usuario espera una respuesta antes de actuar de nuevo | Representa mejor tráfico real de internet, donde las peticiones llegan sin esperar a las anteriores |

Esta diferencia es importante para interpretar el escenario de **estrés**: el
throughput se mantuvo casi igual entre 200 y 600 VUs (13,120 req/s, prácticamente
el mismo que en baseline), lo cual en un modelo cerrado significa que el
sistema **dejó de escalar** — no porque no recibiera más carga, sino porque el
modelo cerrado automáticamente "frena" el envío cuando cada respuesta tarda
más. En un modelo abierto, ese mismo nivel de saturación se habría visto como
una cola creciente y una tasa de error mucho más alta, no como un techo
estable de throughput.

## Por qué importa para este taller

El repositorio del taller también define un modelo `arrival` (abierto, solo
en el script de votantes) precisamente para ilustrar este contraste. Aunque
el análisis de este documento se centra en los cuatro escenarios cerrados
(baseline, carga, estrés, spike), vale la pena tenerlo en cuenta: **un
sistema puede parecer estable en modelo cerrado y no serlo en producción**,
donde el tráfico real se comporta de forma abierta.