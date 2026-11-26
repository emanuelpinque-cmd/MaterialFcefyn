---
tags: [pcyp, coloquio, hilos, rdp]
---
# Cantidad y responsabilidad de hilos
↩ [[00 Índice Coloquio PCyP]]

Referencia: *Algoritmos para determinar cantidad y responsabilidad de hilos en sistemas embebidos modelados con Redes
de Petri* (S3PR, cátedra, citado en el enunciado del TP Final).

## Problema
Dada una RdP que modela el sistema, ¿**cuántos hilos** hacen falta para ejecutarla con el **máximo paralelismo**, y
**qué transiciones** dispara cada uno (su responsabilidad)?
- Con menos hilos se pierde paralelismo.
- Con más hilos se agrega sobrecarga y contención inútil: hilos que siempre esperan.

## Reglas (resumen del enunciado)
1. **Se parte de los T-invariantes**: cada uno es un "camino de trabajo".
2. **Caso 1: conflicto entre invariantes.** Si un invariante entra en conflicto con otro (comparten una plaza de la que
   salen transiciones distintas), hay **un hilo** encargado de las transiciones **anteriores al conflicto** y después
   **un hilo por invariante** para el resto.
3. **Caso 2: join.** Si un invariante se une con otro (convergen en una plaza), después del join hay **tantos hilos
   como tokens simultáneos** puede tener esa plaza, encargados de las transiciones restantes, porque queda un solo camino.
4. **Máximo de tokens simultáneos** en las plazas de un segmento: sale de los **P-invariantes**. Ese es el máximo de
   hilos útiles para ese segmento.
5. Se dibuja la red con **colores por hilo** (cada color es una responsabilidad).

## Ejemplo: TP Final
![[img/tp_hilos.png]]
*Asignación de hilos del TP Final.*

- Conflicto en P1 (T1, T4, T6) → 1 hilo para T0, más 1 por invariante: tarjeta (T1-T2-T3), alto riesgo (T4-T5) y
  transferencia (T6-T7-T8).
- Join en P9 → por IP1, P9 puede tener hasta 3 tokens → **3 hilos** para T9.
- **Total: 7 hilos.** (Es discutible: P0 también puede tener 3 tokens; se elige 1 hilo para T0 por la letra del Caso 1.)

## Relación con la seguridad de la red
**Si la red es segura y hay un hilo por plaza**, nunca hay dos hilos en la misma actividad, lo que garantiza la
exclusión mutua de esa actividad (pregunta del 2.º parcial) → [[22 Propiedades de las RdP]].

## 🎤 Preguntas de coloquio
- ¿Cómo determinó la cantidad de hilos de su TP? Justifique con los casos de conflicto y join.
- ¿Qué pasa si se ponen más hilos que tokens posibles en un segmento? ¿Y menos?
- ¿Qué relación hay entre los P-invariantes y la cantidad de hilos?
