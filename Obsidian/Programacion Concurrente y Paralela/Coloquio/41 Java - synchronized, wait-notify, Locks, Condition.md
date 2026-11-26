---
tags: [pcyp, coloquio, java]
---
# Java: synchronized, wait/notify, Locks, Condition
↩ [[00 Índice Coloquio PCyP]]

## Lock intrínseco y `synchronized`
![[img/synchronized_exclusion_mutua.jpg]]

- **Todo objeto tiene un lock (monitor) intrínseco.** Las **clases** también tienen el suyo, para los métodos
  `static synchronized`, y es independiente del de las instancias.
- **Método `synchronized`**: toma el lock de `this` (o de la clase, si es static). Dos métodos synchronized del
  **mismo objeto** se excluyen mutuamente; en objetos distintos, no.
- **Bloque `synchronized (obj) { ... }`**: toma el lock de `obj`. Tiene **granularidad más fina** y sirve para proteger
  objetos que no fueron diseñados para concurrencia (ejemplo de la filmina: `synchronized(valores){...}` sobre un array).
- **Reentrante**: el hilo que tiene el lock puede volver a entrar a otros métodos synchronized del mismo objeto.
- Garantiza **exclusión mutua** y **visibilidad** (*happens-before*: lo que se escribe antes de soltar el lock es visible
  para quien lo toma después).

## wait / notify / notifyAll (la variable de condición implícita)
Solo pueden llamarse **dentro de synchronized sobre ese objeto**; si no, lanzan `IllegalMonitorStateException`.

> [!important] ¿Qué hace `wait()`? (pregunta del 1.er parcial)
> 1. **Libera el lock** del objeto (a diferencia de `sleep`).
> 2. Pone al hilo en el **wait set** del objeto (estado WAITING).
> 3. Cuando otro hilo hace `notify`/`notifyAll` (o hay una interrupción, un timeout o un *spurious wakeup*), el hilo
>    **compite de nuevo por el lock**. Recién cuando lo obtiene, `wait()` retorna.

- **Siempre** se usa `while (!condicion) wait();`, nunca `if`. Motivos: (a) Java es **Signal and Continue**, así que la
  condición puede haber cambiado cuando el hilo retoma el lock; (b) los *spurious wakeups*; (c) `notifyAll` despierta
  a hilos que esperan condiciones distintas.
- **`notify()`** despierta a **uno** (arbitrario). **`notifyAll()`** despierta a **todos**. Con una sola variable de
  condición compartida por varias condiciones distintas, `notify` puede despertar al hilo equivocado y perder la señal,
  así que conviene `notifyAll` o usar `Condition`.

## Interfaz `Lock` (java.util.concurrent.locks)
```java
Lock lock = new ReentrantLock(true);   // true = fair
Condition noLleno = lock.newCondition(), noVacio = lock.newCondition();
lock.lock();
try {
    while (lleno()) noLleno.await();
    poner(x);
    noVacio.signal();
} finally { lock.unlock(); }           // ¡siempre en finally!
```
Ventajas sobre `synchronized`:
- **Varias `Condition` por lock**: una por condición (en el monitor con RdP, **una por transición**).
- `tryLock()` / `tryLock(timeout)`: intentar sin bloquearse, lo que ayuda a evitar deadlocks.
- `lockInterruptibly()`: la espera del lock se puede interrumpir.
- **Fairness** configurable.
- Bloques no estructurados: se puede tomar en un método y soltar en otro (con cuidado).

Desventaja: **hay que liberar a mano** (`finally`). Si se olvida, el lock queda tomado para siempre.

`Condition`: `await()` ≈ `wait`, `signal()` ≈ `notify`, `signalAll()` ≈ `notifyAll`, `awaitNanos`, `awaitUntil`.

## volatile y atómicos
- `volatile`: garantiza **visibilidad** y orden (no se cachea en registros), **pero no atomicidad** (`v++` sigue
  teniendo carrera). Sirve para flags (`volatile boolean corriendo`).
- `AtomicInteger`, `AtomicLong`, `AtomicReference`: operaciones atómicas sin lock basadas en **CAS**
  (`incrementAndGet`, `compareAndSet`) → [[04 Exclusión mutua - requisitos y mecanismos]].

## 🎤 Preguntas de coloquio
- ¿Qué hace `synchronized`? ¿Sobre qué objeto toma el lock un método static synchronized?
- ¿Qué acciones realiza `wait()`? ¿Por qué se usa dentro de un `while`?
- `notify` vs `notifyAll`. ¿Cuándo puede fallar `notify`?
- Ventajas de `ReentrantLock` + `Condition` sobre `synchronized`.
- `volatile` vs `synchronized` vs atómicos.
