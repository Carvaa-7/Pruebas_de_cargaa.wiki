# Inicio

## Dominio del sistema

**Registraduria** es una API REST construida con **Spring Boot** que expone un único
endpoint crítico:

POST /register


El servicio recibe el registro de una persona en formato JSON:

```json
{
  "name": "Ana",
  "id": 100,
  "age": 30,
  "gender": "FEMALE",
  "alive": true
}
```

y aplica reglas de negocio sobre esos datos para decidir si el registro es válido.
La persistencia se hace contra una base de datos **H2 en memoria**.

El servicio puede responder cinco resultados de negocio distintos, cada uno
correspondiente a una regla del dominio:

| Respuesta      | Significado                                    |
|----------------|-------------------------------------------------|
| `VALID`        | Persona viva, mayor de edad, id no registrado   |
| `UNDERAGE`     | Edad menor a 18 años                            |
| `DEAD`         | `alive = false`                                 |
| `INVALID_AGE`  | Edad negativa o mayor a 120 años                |
| `DUPLICATED`   | El `id` ya fue registrado previamente           |

Este dominio, aunque simple, es representativo de un caso real de registro
ciudadano: hay validaciones de negocio, una restricción de unicidad, y el
servicio debe sostener el registro simultáneo de un volumen alto de personas
sin perder consistencia ni degradar su tiempo de respuesta.

## Objetivos de rendimiento del taller

El taller busca responder, con evidencia y no con intuición, tres preguntas
sobre el sistema:

1. **¿Cuánto tráfico puede sostener el servicio** manteniendo los tiempos de
   respuesta dentro de un objetivo de negocio (SLO)?
2. **¿Dónde se rompe primero** cuando la carga supera lo esperado, y qué forma
   tiene esa ruptura (degradación gradual vs. colapso)?
3. **¿El sistema se recupera** ante un pico repentino de tráfico, o el pico
   deja daño (errores, conexiones agotadas, estado inconsistente)?

Para responder esto se definieron los siguientes **SLO** (Service Level
Objectives), usados como criterio de aceptación en todos los escenarios:

| Métrica            | Objetivo       |
|---------------------|----------------|
| Latencia p95        | ≤ 300 ms       |
| Latencia p99        | ≤ 800 ms       |
| Tasa de error       | < 1%           |
| Throughput base     | ≥ 100 req/s    |

Sobre esta base se diseñaron cuatro escenarios de prueba —baseline, carga,
estrés y pico (spike)— documentados en la sección [Tipos de pruebas](Tipos-de-pruebas),
ejecutados con **k6** como se detalla en [Ejecución](Ejecucion), y cuyos
resultados y hallazgos se analizan en [Resultados](Resultados) y
[Conclusiones técnicas](Conclusiones-tecnicas).