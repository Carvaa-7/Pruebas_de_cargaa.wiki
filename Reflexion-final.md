# Reflexión final

## ¿Qué métrica fue más sensible y por qué?

La **tasa de error**, sin comparación. La latencia (p95) subió de forma
gradual y predecible a lo largo de los escenarios (2.84 ms → 17.58 ms →
53.52 ms), siempre dentro del SLO, incluso en el escenario de estrés más
agresivo. La tasa de error, en cambio, se mantuvo en 0% durante tres
escenarios completos y luego **saltó a 39.7% en un solo escenario** (spike),
sin ningún paso intermedio de advertencia. Esto revela algo importante: en
este sistema, la latencia se degrada de forma continua, pero la
disponibilidad se rompe de forma discontinua — el pool de conexiones no
"se pone lento", **se agota**, y cuando se agota, cada conexión adicional
falla en vez de simplemente demorar más. Eso hace que el error rate sea la
métrica que primero avisa que algo estructural, no solo de capacidad, está
mal.

## ¿Cuál fue el principal cuello de botella y cómo se mitigó?

La ausencia de un pool de conexiones JDBC. `RegistryRepository` abría una
conexión nueva con `DriverManager.getConnection()` en cada operación —dos
por petición, ya que cada registro hace un `existsById` y un `save`—, y bajo
un aumento súbito de 50 a 300 usuarios concurrentes en un minuto, la base H2
no pudo absorber el volumen de conexiones abriéndose y cerrándose a esa
velocidad. Se mitigó agregando **HikariCP** (`maxPoolSize=20`, `minIdle=5`),
que reutiliza un conjunto fijo de conexiones en vez de crear una por
operación. El mismo escenario, repetido sin cambiar ningún otro parámetro,
pasó de 39.7% de error a 0%, y de 2,835 a 16,726 req/s — evidencia directa de
que la causa era esa y no otra.

## ¿Qué cambiarías del diseño para mejorar el rendimiento?

Dos cambios, en orden de impacto esperado:

1. **Externalizar la configuración de conexión a base de datos** como un
   parámetro de infraestructura desde el inicio del proyecto, no como una
   corrección posterior. El pool de conexiones debería haber sido parte del
   diseño original del `RegistryRepository`, no un parche encontrado bajo
   presión de una prueba de carga; eso habría evitado que el defecto
   llegara siquiera a manifestarse en spike.

2. **Reemplazar H2 en memoria por una base de datos externa** (PostgreSQL o
   similar), incluso para pruebas locales. H2 en memoria esconde
   comportamientos reales de concurrencia y de red que sí aparecerían con un
   motor de base de datos real, y el análisis actual no puede distinguir
   cuánto del límite observado en estrés (13,120 req/s estancado) es un
   límite de la aplicación y cuánto es una particularidad de H2.

En conjunto, ambos cambios apuntan a la misma idea: **el rendimiento no se
arregla al final, se diseña desde el principio**. Una prueba de carga bien
hecha no reemplaza ese diseño — solo revela, con evidencia, dónde no se hizo.