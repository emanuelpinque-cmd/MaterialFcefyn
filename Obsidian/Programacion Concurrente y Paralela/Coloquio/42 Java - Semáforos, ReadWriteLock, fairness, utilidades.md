---
tags: [pcyp, coloquio, java]
---
# Java: Semáforos, ReadWriteLock, fairness y utilidades de sincronización
↩ [[00 Índice Coloquio PCyP]]

## ReentrantReadWriteLock
![[img/java_readwritelock_codigo.jpg]]
*Práctico: PricesInfo con lock de lectura en los get y de escritura en setPrices.*

Tiene **dos locks**: uno de **lectura** y otro de **escritura**.
- **Varios lectores** a la vez.
- **Un solo escritor**, y mientras escribe **no hay lectores**.

Ejemplo de la clase: `PricesInfo` con `getPrice1/2` (read lock) y `setPrices` (write lock); 5 lectores y 1 escritor.

> [!question] ¿Cuándo conviene? (filmina)
> **A)** Una base de datos que se modifica **muy esporádicamente** y se consulta continuamente: **sí**.
> **B)** Precios que cambian **continuamente** con pocas consultas: **no**, porque puede ser **más caro** que un lock
> simple.

Es **responsabilidad del programador** usar el lock correcto. Por ejemplo, modificar datos con el read lock es un error.

## Fairness (equidad)
`ReentrantLock` y `ReentrantReadWriteLock` aceptan `fair` en el constructor:
- **false (NON-FAIR, por defecto)**: al liberar el lock **no hay criterio** de selección. Un hilo que recién llega
  puede ganarle a los que esperan (*barging*). Da **más throughput**, pero hay **riesgo de inanición**.
- **true (FAIR)**: se elige al hilo que **más tiempo lleva esperando** (FIFO). **Evita la inanición**, con algo de
  menor rendimiento.
- **`tryLock()` no respeta la fairness**: no duerme ni encola.

Experimento de la clase (PrintQueue en dos etapas): con FAIR, cuando el primer hilo suelta y re-pide el lock, entra el
**segundo** hilo creado; con NON-FAIR, el primero suele volver a tomarlo.

## Semaphore
`new Semaphore(permisos, fair)`; `acquire()` (P), `release()` (V), `tryAcquire()`, `acquire(n)`.
- **Binario** (1 permiso) para exclusión mutua. **Contador** para N recursos (por ejemplo, 3 impresoras).
- A diferencia de un lock, **no tiene dueño**: cualquier hilo puede hacer `release`.

→ Teoría: [[05 Semáforos]]

## Otras utilidades de `java.util.concurrent`
| Clase | Uso |
|---|---|
| `CountDownLatch(n)` | Un hilo espera (`await`) a que **n eventos** ocurran (`countDown`). **No se reinicia** |
| `CyclicBarrier(n, accion)` | n hilos se esperan **entre sí** en un punto común. **Reutilizable** |
| `Phaser` | Barrera por fases, con participantes dinámicos |
| `Exchanger<V>` | Dos hilos intercambian datos en un punto de encuentro |
| `ThreadLocal<T>` | Una copia de la variable **por hilo**, así que no hay datos compartidos |
| Colecciones concurrentes | `ConcurrentHashMap`, `CopyOnWriteArrayList`, `ConcurrentLinkedQueue`, `BlockingQueue` (`ArrayBlockingQueue`, `LinkedBlockingQueue`, `PriorityBlockingQueue`, `DelayQueue`, `SynchronousQueue`) |

## 🎤 Preguntas de coloquio
- ¿Cuándo es óptimo un ReadWriteLock y cuándo no?
- ¿Qué significa un lock *fair*? ¿Ventajas y desventajas? ¿Funciona con `tryLock`?
- Diferencia entre `Semaphore` y `ReentrantLock`.
- `CountDownLatch` vs `CyclicBarrier`.
