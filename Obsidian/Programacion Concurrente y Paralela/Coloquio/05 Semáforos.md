---
tags: [pcyp, coloquio, modulo2]
---
# Semáforos (Dijkstra, 1965/68)
↩ [[00 Índice Coloquio PCyP]]

## Definición
Un **semáforo** es una variable entera **s ≥ 0** con una **cola de procesos bloqueados**, a la que solo se accede con
dos operaciones **atómicas** (y la inicialización):
- **P(s)** / `wait` / `acquire` (de *proberen*, probar): si `s > 0`, decrementa; si no, el proceso **se bloquea** en la cola.
- **V(s)** / `signal` / `release` (de *verhogen*, incrementar): si hay bloqueados, **despierta a uno**; si no, incrementa `s`.

Es una primitiva **pasiva y de bajo nivel**: no tiene datos propios del recurso, solo cuenta permisos.

## Tipos
- **Binario (mutex)**: toma valores 0 o 1. Sirve para exclusión mutua: `P(m); SC; V(m)`.
- **Contador (general)**: inicializado en N. Controla un **recurso con N instancias** (N impresoras, N lugares en un buffer).
- **Fuerte o débil**: el fuerte despierta en orden FIFO (no hay inanición); el débil no garantiza orden.

## Usos
1. **Exclusión mutua**: semáforo binario inicializado en 1.
2. **Sincronización (señalización)**: semáforo inicializado en 0. *A* hace `V(s)` cuando termina algo y *B* hace `P(s)`
   para esperarlo, lo que garantiza que *A* ocurre antes que *B*.
3. **Contar recursos**.

## Productor-Consumidor con buffer acotado
![[img/prodcons_rdp_pipe.jpg]]
*Productor-consumidor con semáforos mutex/full/empty modelado en PIPE, con sus P-invariantes (Sincronización basada en memoria).*

```text
mutex = 1, vacios = N, llenos = 0
Productor: P(vacios); P(mutex); poner(); V(mutex); V(llenos)
Consumidor: P(llenos); P(mutex); sacar(); V(mutex); V(vacios)
```
> [!warning] El orden de los P importa
> Si el productor hace `P(mutex)` antes de `P(vacios)` con el buffer lleno, toma el mutex y se bloquea, y el consumidor
> no puede entrar: **deadlock**.

Equivalente en RdP: plazas `vacios`/`llenos` complementarias, con el invariante `vacios + llenos + en_uso = N`
→ [[24 Modelado clásico con RdP]].

## Lectores-Escritores
Varios lectores pueden leer a la vez, pero un escritor necesita exclusividad. Con prioridad a lectores hay riesgo de
inanición de los escritores (y viceversa). En Java: `ReentrantReadWriteLock` → [[42 Java - Semáforos, ReadWriteLock, fairness, utilidades]].

## Debilidades (por qué se pasó a monitores)
Según la filmina de *Monitores*:
- **Olvidar o invertir** un P o un V corrompe el sistema: deadlock o falta de exclusión.
- El control de la concurrencia queda en manos del programador, con **las primitivas desparramadas** por todo el código.
- La **misma primitiva** sirve para exclusión mutua y para sincronización, así que cuesta distinguir qué hace cada una.
- Los programas son difíciles de **probar y mantener**.

→ Solución: [[06 Monitores]].

## Relación con RdP
Un semáforo es **una plaza**: su marcado es el valor del semáforo. `P` es una transición que **consume** un token de la
plaza; `V` es una transición que **produce** uno. La cola de bloqueados son las transiciones no sensibilizadas.

## 🎤 Preguntas de coloquio
- Defina semáforo y sus operaciones. ¿Por qué tienen que ser atómicas?
- Diferencia entre semáforo binario y contador. ¿Semáforo binario = mutex? (Casi: el mutex tiene *dueño*, solo lo libera quien lo tomó.)
- Resuelva productor-consumidor con semáforos. ¿Qué pasa si se invierte el orden de los P?
- ¿Qué debilidades tienen los semáforos frente a los monitores?
- ¿Cómo se modela un semáforo con una RdP?
