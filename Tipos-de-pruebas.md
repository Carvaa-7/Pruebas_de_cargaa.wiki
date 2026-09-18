# Tipos de pruebas

Se implementaron y ejecutaron cuatro tipos de prueba de rendimiento sobre el
endpoint `POST /register`. Cada uno responde a una pregunta distinta sobre el
comportamiento del sistema.

## 1. Baseline (línea base)

Establece el punto de referencia del sistema **sin ningún tipo de presión**:
una carga baja y constante que sirve para comparar contra los demás
escenarios y detectar regresiones futuras.

| Parámetro   | Valor          |
|-------------|----------------|
| VUs         | 20 (constante) |
| Duración    | 5 minutos      |
| Modelo      | Cerrado        |
| Propósito   | Referencia estable para comparar |

## 2. Carga (load)

Simula la **demanda esperada en producción**: una rampa de usuarios que sube
gradualmente, se mantiene un tiempo prolongado, y luego baja. Es el escenario
más representativo del uso normal del sistema.

| Parámetro   | Valor                                              |
|-------------|-----------------------------------------------------|
| VUs         | 0 → 200 (rampa de 2 min), sostenido 10 min, baja 2 min |
| Duración    | 14 minutos                                          |
| Modelo      | Cerrado                                             |
| Propósito   | Comportamiento del sistema en carga esperada        |

## 3. Estrés (stress)

Empuja al sistema **más allá de su capacidad normal**, buscando el punto de
saturación: el nivel de carga en el que el sistema deja de escalar aunque se
le siga enviando más tráfico.

| Parámetro   | Valor                              |
|-------------|--------------------------------------|
| VUs         | 200 → 600 (rampa de 5 min), sostenido 3 min |
| Duración    | 10 minutos                          |
| Modelo      | Cerrado                             |
| Propósito   | Encontrar el punto de saturación    |

## 4. Picos (spike)

Aplica un **aumento brusco y repentino** de usuarios concurrentes, simulando
un evento inesperado (una promoción, una noticia, un cierre de plazo). Mide
la capacidad de recuperación (resiliencia) del sistema, no su capacidad
sostenida.

| Parámetro   | Valor                          |
|-------------|----------------------------------|
| VUs         | 50 → 300 en 1 minuto, vuelve a 50 |
| Duración    | 4 minutos                       |
| Modelo      | Cerrado                         |
| Propósito   | Recuperación tras un pico súbito |

Este fue, en la práctica, **el escenario más revelador del taller**: el
aumento brusco de conexiones concurrentes fue lo que expuso el defecto de
ausencia de pool de conexiones (ver [PERF-01 en Resultados](Resultados)),
algo que ninguno de los otros tres escenarios llegó a manifestar.

## Comparación rápida

| Escenario | Qué mide                        | Velocidad del cambio de carga |
|-----------|----------------------------------|-------------------------------|
| Baseline  | Comportamiento normal, sin presión | Ninguna (constante)        |
| Carga     | Comportamiento esperado en producción | Gradual                 |
| Estrés    | Límite de capacidad              | Gradual pero agresiva          |
| Spike     | Resiliencia ante lo inesperado    | Abrupta                        |