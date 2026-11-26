---
tags: [pcyp, coloquio, java]
actualizado: 2026-11-26
fuente: "Práctico 'Thread Factory, Executors' (Clase 8, 2024) y Práctico Clase 7 (Daemons, ThreadLocal)"
---
# Java: ThreadFactory y Executors
↩ [[00 Índice Coloquio PCyP]] · antes: [[40 Java - hilos, ciclo de vida, interrupt, sleep, join]]

## Patrón Factory
- Es uno de los patrones más usados en POO. Es **creacional**: da una interfaz para crear una familia de objetos
  **sin especificar la clase concreta**. Se usa la factory en lugar de `new`.
- Ventajas de **centralizar** la creación:
  - es fácil **cambiar** la clase de los objetos creados o cómo se crean;
  - es fácil **limitar** la creación (por ejemplo, solo *n* objetos de una clase);
  - es fácil generar **estadísticas** de los objetos creados.
- Ejemplo de la filmina: clase abstracta `Factura`, subclases que implementan `getImporteIva()` distinto, y una
  `FacturaFactory` que conoce los tipos, crea la correcta según el cliente, numera las facturas y abstrae al resto
  del código de las clases concretas.

## ThreadFactory
![[img/java_threadfactory_codigo.jpg]]

- Interfaz de Java para aplicar el patrón a los hilos. Tiene **un solo método**: **`newThread(Runnable r)`**, que
  recibe un `Runnable` y devuelve un `Thread`.
- Muchas factories son solo `return new Thread(r);`, pero permiten: crear hilos **personalizados** (nombre,
  prioridad, daemon), **guardar estadísticas** y **validar** cuántos se crean.
- Ejercicio 10, capítulo 1 del Cookbook: `MyThreadFactory` que cuenta los hilos creados y guarda estadísticas.
- **Importante**: si se usa una factory, **todos** los hilos del programa deben crearse de la misma manera.

```java
// MyThreadFactory: crea hilos con nombre y lleva estadisticas
public class MyThreadFactory implements ThreadFactory {
    private int counter = 0;
    private final String name;
    private final List<String> stats = new ArrayList<>();

    public MyThreadFactory(String name) { this.name = name; }

    @Override
    public Thread newThread(Runnable r) {
        Thread t = new Thread(r, name + "-Thread_" + counter);   // nombre unico
        counter++;
        stats.add("Creado hilo " + t.getId() + " con nombre " + t.getName());
        return t;
    }
}
```

## Executor
- En una aplicación concurrente normalmente se crea un hilo por tarea; con muchas tareas eso es caro y difícil de
  administrar. El **Executor framework** separa la **tarea** (`Runnable`) del **mecanismo de ejecución** (un pool de
  hilos que se reutilizan).
- `Executors.newFixedThreadPool(n)`: un pool con **n** hilos fijos; las tareas que sobran esperan en una cola.
- `executor.execute(tarea)` envía la tarea.
- **Hay que llamar a `shutdown()`**: si no, los hilos del pool siguen vivos esperando tareas y **la JVM no
  termina**. Después de `shutdown()` no se aceptan tareas nuevas, pero se terminan las que estaban.
- Ventajas: **reutilizar** hilos, **acotar** cuántos corren a la vez y no administrar hilos a mano.

## Daemons y ThreadLocal (Práctico Clase 7)
![[img/java_daemon_codigo.jpg]]

- **Hilo daemon** (`setDaemon(true)` **antes** de `start()`): prioridad muy baja, corre cuando no corre nada más del
  programa. **Cuando los únicos hilos vivos son daemons, la JVM termina** y los mata. Se usan para servicios en
  segundo plano (ejemplo: un `CleanerTask` que borra de una cola los eventos con más de 10 s; 3 `WriterTask` escriben
  un evento por segundo y la cola oscila entre 27 y 30).
- Pregunta de parcial: *"Main, varios productores y dos daemons: ¿cuándo termina el programa?"* → **cuando terminan
  el main y todos los productores** (hilos no daemon); en ese momento la JVM finaliza los dos daemons.
- **`ThreadLocal`**: cada hilo tiene **su propia copia** de la variable. Sirve cuando varios hilos ejecutan el mismo
  `Runnable` y cada uno necesita un dato propio (por ejemplo, la fecha de inicio de cada hilo) sin sincronizar.

> [!info] Fuera de lo visto en 2026
> Fork/Join (work-stealing) no se dio. **Virtual threads** aparece **solo nombrado** en la tabla de versiones de
> Java (JDK 21) de "Java Conceptos Básicos". Si te preguntan: es un hilo liviano que maneja la JVM (modelo M:N),
> útil para tareas de E/S, no para cómputo intensivo.

## 🎤 Preguntas de coloquio
- ¿Qué es el patrón Factory y qué ventajas tiene? ¿Qué método tiene `ThreadFactory`?
- ¿Por qué usar un pool de hilos en lugar de crear un hilo por tarea? ¿Qué pasa si no se hace `shutdown()`?
- ¿Qué es un hilo daemon? ¿Cuándo termina un programa con daemons?
- Un caso donde haga falta `ThreadLocal` y por qué.
