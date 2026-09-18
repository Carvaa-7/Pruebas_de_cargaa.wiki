# Mejoras propuestas

Con base en los hallazgos de [Resultados](Resultados) y
[Conclusiones técnicas](Conclusiones-tecnicas), se proponen las siguientes
acciones, ordenadas de mayor a menor prioridad:

## 1. Ya implementada: pool de conexiones (HikariCP)

Corrige directamente el defecto PERF-01. Ya validada con evidencia: +490% de
throughput y 0% de errores en el mismo escenario spike que antes fallaba.
Pendiente de afinar en el tiempo: monitorear si `maxPoolSize=20` sigue
siendo suficiente si el volumen de tráfico esperado crece.

## 2. Observabilidad correlacionada (cliente + servidor)

Actualmente el análisis se basa solo en las métricas que reporta k6 del lado
del cliente. El servicio ya expone Actuator con métricas de servidor
(`http.server.requests`, `jvm.threads.live`, `jvm.gc.pause`). Comparar el p95
que ve k6 contra el p95 que reporta el servidor permitiría distinguir cuánto
tiempo se va en la red/cola de espera y cuánto en el procesamiento real,
señalando con más precisión el próximo cuello de botella antes de que se
convierta en un incidente.

## 3. Prueba de resistencia (soak)

Ninguno de los cuatro escenarios ejecutados corre por más de 14 minutos. Una
prueba `soak` de varias horas a carga moderada permitiría detectar fugas de
memoria o degradación progresiva por acumulación de recursos (conexiones,
hilos, objetos no liberados) que los escenarios cortos no alcanzan a mostrar.

## 4. Modelo de carga abierto (open model)

Repetir al menos el escenario de estrés en modelo abierto (tasa de llegada
fija en vez de VUs fijos) expondría con más claridad el punto real de
saturación — en modelo cerrado, el sistema "se protege" reduciendo el
throughput en vez de acumular una cola visible.

## 5. Ajuste fino del tamaño del pool

El valor de `maxPoolSize=20` fue una primera corrección razonable, no un
óptimo medido. Un siguiente paso sería repetir el escenario de estrés (200→600
VUs) con distintos tamaños de pool (10, 20, 40, 60) para encontrar el punto
donde agregar más conexiones deja de mejorar el throughput — ese punto indica
si el siguiente cuello de botella está en la aplicación o en la capacidad de
H2 misma.

## 6. Migrar de H2 a una base de datos externa

H2 en memoria es adecuado para pruebas locales, pero no representa el
comportamiento de una base de datos real bajo concurrencia (bloqueos,
latencia de red, límites de conexiones del motor). Repetir los escenarios
contra PostgreSQL o MySQL, incluso en un contenedor local, daría resultados
más representativos de producción.