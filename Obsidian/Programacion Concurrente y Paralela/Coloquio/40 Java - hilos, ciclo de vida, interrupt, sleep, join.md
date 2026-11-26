---
tags: [pcyp, coloquio, java]
---
# Java: hilos, ciclo de vida, interrupt, sleep, join
↩ [[00 Índice Coloquio PCyP]]

## Crear hilos
1. `class MiHilo extends Thread { public void run() {...} }`
2. `class Tarea implements Runnable { public void run() {...} }` y `new Thread(tarea).start()`. **Preferible**: separa
   la tarea del mecanismo y deja libre la herencia.
3. Lambdas: `new Thread(() -> ...).start()`.
4. Con un `ThreadFactory` o un `Executor` (pool de hilos) → [[43 Java - ThreadFactory y Executors]].

> [!important] `start()` vs `run()` (pregunta del 1.er parcial)
> `start()` **crea un hilo nuevo** que ejecuta `run()` **concurrentemente**. Llamar a `run()` directamente lo ejecuta
> **en el hilo actual**, de forma **secuencial**, como un método común: no hay concurrencia. Llamar dos veces a
> `start()` lanza `IllegalThreadStateException`.

## Estados de un hilo (`Thread.State`)
![[img/java_thread_estados.jpg]]

| Estado | Cuándo |
|---|---|
| **NEW** | Creado, todavía sin `start()` |
| **RUNNABLE** | Listo o ejecutándose (Java no distingue *ready* de *running*; lo decide el planificador) |
| **BLOCKED** | Espera tomar un **lock de monitor** (`synchronized`) que tiene otro hilo |
| **WAITING** | Espera **indefinida**: `wait()`, `join()`, `LockSupport.park()` o `Condition.await()`. Otro hilo tiene que notificarlo |
| **TIMED_WAITING** | Espera con tiempo: `sleep(ms)`, `wait(ms)`, `join(ms)` |
| **TERMINATED** | Terminó `run()`, normalmente o por excepción |

> En el parcial se aceptó la versión "clásica": new, ready-to-run, running, blocked, waiting, sleeping, dead.
> Diferencia clave: **blocked** es esperar el lock; **waiting** es haber liberado el lock y esperar una notificación.

## Atributos
- **id**, **nombre**, **prioridad** (1 a 10, es solo una *sugerencia* al planificador), **estado**.
- **Daemon**: hilo de servicio. **La JVM termina cuando terminan todos los hilos no-daemon**, aunque queden daemons
  corriendo. Se marca con `setDaemon(true)` **antes** de `start()`. Ejemplo de la clase 7: un hilo de limpieza.
- **UncaughtExceptionHandler**: maneja las excepciones no capturadas en `run()`.

## Interrupción (cancelación cooperativa)
![[img/java_interrupt.jpg]]

- `t.interrupt()` **marca el flag** de interrupción: es una petición "gentil". **El hilo puede ignorarla.**
- El hilo la consulta con `isInterrupted()` (no limpia el flag) o `Thread.interrupted()` (estático, **limpia** el flag).
- Si el hilo está en `sleep`, `wait` o `join`, recibe **`InterruptedException`** y **el flag se limpia**. Hay que
  terminar, o restaurar el flag con `Thread.currentThread().interrupt()`.
- Ejemplo de la clase (FileSearch): búsqueda recursiva que chequea la interrupción y lanza `InterruptedException`
  para salir de toda la recursión.

## sleep y join
![[img/java_join.jpg]]
*Práctico "Waiting for the finalization": el main espera con join() a que terminen los otros hilos.*

- `Thread.sleep(ms)`: suspende el hilo actual. **No libera locks.** `TimeUnit.SECONDS.sleep(1)` es más legible.
- `t.join()`: el hilo actual **espera a que t termine**. `join(ms)` espera con límite.

## Programa que termina
Un programa Java termina cuando **todos los hilos no-daemon terminaron**. En el TP Final hay que garantizar que ningún
hilo quede bloqueado para siempre: se despierta a todos y se sale del bucle.

## 🎤 Preguntas de coloquio
- ¿Qué pasa si se llama a `run()` en vez de `start()`?
- Enumere y explique los estados de un hilo. Diferencia entre BLOCKED y WAITING.
- ¿Qué es un hilo daemon? ¿Cuándo termina un programa Java?
- ¿Cómo funciona la interrupción? ¿Qué pasa si el hilo está en `sleep()`?
- ¿`sleep` libera el lock? ¿Y `wait`?
