---
tags: [pcyp, coloquio, modulo2]
---
# Monitores
↩ [[00 Índice Coloquio PCyP]]

## Origen y definición
Dijkstra (1971) → **Brinch Hansen** (1973, Concurrent Pascal) → **Hoare** (1974).

Un **monitor** es un **mecanismo de alto nivel** (un módulo u objeto) que **encapsula**:
- las **variables permanentes** que representan el estado del recurso compartido,
- los **procedimientos exportados**, que son las únicas operaciones sobre el recurso,
- el **código de inicialización**.

Garantiza que:
1. **Todos sus procedimientos se ejecutan en exclusión mutua**, de forma automática (no la programa el usuario).
2. La **sincronización por condición** se hace con **variables de condición**.

> "Un monitor es una instancia de una clase que puede ser usada de forma segura por múltiples threads." Es como una
> **aduana** que deja o no pasar al recurso.

## Variables de condición
Son "contenedores" (colas) de hilos que esperan que se cumpla una condición sobre el estado del monitor.
- **`wait(c)`**: el hilo **libera el monitor** y se duerme en la cola de `c`.
- **`signal(c)`**: si la cola está vacía **no pasa nada** (a diferencia de `V` en un semáforo, que no tiene memoria);
  si no está vacía, despierta a uno según la **política**.

## Las colas de un monitor
![[img/monitor_estructura_colas.jpg]]
*Filmina "Estructura básica de un monitor": cola de entrada, colas de condición y cola de cortesía (Monitores, clase 21-27 set).*

- **E (entrada)**: hilos que piden entrar al monitor.
- **c.q (condición)**: una cola por cada variable de condición.
- **S (cortesía / urgente)**: hilos que hicieron `signal` y cedieron el monitor.

Hay que darle **prioridad al hilo despertado** sobre los que esperan en la entrada. Si no, un recién llegado puede
"robarle" el recurso y causar **postergación indefinida**.

## Políticas de señalización (disciplinas)
> [!example]- Filminas de las políticas (diagramas de colas de la cátedra)
> ![[img/monitor_signal_and_continue.jpg]]
> ![[img/monitor_signal_and_urgent_wait.jpg]]
> ![[img/monitor_signal_wait_y_exit.jpg]]
> Desigualdades de prioridad que pone la filmina (E = entrada, W = condición, S = cortesía/señalizadores):
> **SC**: E < W < S · **SU**: E < S < W · **SW**: E = S < W · **SX**: E = W < S

| Política | El que señaliza... | El despertado... |
|---|---|---|
| **Signal and Continue (SC)**, Java y Mesa | sigue con el monitor | pasa a la cola de entrada y compite. **La condición puede haber cambiado** → hay que reevaluarla con `while` |
| **Signal and Wait (SW)** | se bloquea y vuelve a competir (cola de entrada) | entra inmediatamente |
| **Signal and Urgent Wait (SU)**, Hoare | se bloquea en la **cola de cortesía S**, con prioridad sobre E | entra inmediatamente. La condición **sigue cumpliéndose** → alcanza un `if` |
| **Signal and Exit (SX)** | sale del monitor (signal al final del procedimiento) | toma el monitor |

> [!important] Pregunta del 2.º parcial
> **¿Qué resuelven las políticas de reactivación (entrada, waiting, cortesía)?** Establecen la **prioridad relativa**
> entre las colas de entrada, de condición y de cortesía: a quién se le da el monitor cuando se libera. Así se evita
> que los hilos de entrada le ganen a un hilo señalizado cuya condición ya se cumplió.

## Monitor en Java
Cada objeto es un monitor implícito:
- `synchronized` da la exclusión mutua;
- hay **una única** variable de condición implícita, con `wait()`, `notify()` y `notifyAll()`;
- la política es **Signal and Continue**, por eso se usa siempre `while (!cond) wait();`;
- con `ReentrantLock` + `newCondition()` se tienen **varias** variables de condición.

Ver [[41 Java - synchronized, wait-notify, Locks, Condition]].

## Lo que propone la cátedra
![[img/monitor_metodos.jpg]]
*Filmina "Métodos en el monitor" (estructura propuesta y código de ejemplo).*

Un monitor que **separe**:
1. la **lógica** del sistema, que es la RdP: estado y condiciones;
2. la **política** del sistema, que surge de la relación entre las colas de entrada, condición y cortesía;
3. las **colas de condición**;
4. las **acciones** que se ejecutan.

Hay que decidir: (1) la estructura general de los métodos, (2) qué condición bloquea en cada cola y (3) qué estrategia
de desbloqueo usar cuando hay varios candidatos. Desarrollado en [[30 Monitor de concurrencia basado en RdP]].

## 🎤 Preguntas de coloquio
- ¿Qué es un monitor? ¿Qué ventajas tiene sobre los semáforos?
- ¿Qué es una variable de condición? ¿En qué se diferencia `signal` de `V` de un semáforo?
- Explique Signal and Continue vs. Signal and Wait vs. Signal and Urgent. ¿Cuál usa Java? ¿Qué consecuencia tiene (`while` vs `if`)?
- ¿Para qué sirve la cola de cortesía?
- ¿Qué resuelven las políticas de reactivación?
