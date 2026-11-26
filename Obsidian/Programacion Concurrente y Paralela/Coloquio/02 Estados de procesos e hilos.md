---
tags: [pcyp, coloquio, modulo1]
actualizado: 2026-11-26
fuente: "Teórico 'Introducción a la Programación Concurrente' (clase 3-7 ago) y parciales 2020-2026"
---
# Estados de procesos e hilos
↩ [[00 Índice Coloquio PCyP]] · ver también [[01 Concurrencia, paralelismo, procesos e hilos]], [[40 Java - hilos, ciclo de vida, interrupt, sleep, join]]

> [!important] Por qué esta nota
> En **todos** los primeros parciales (2020, 2021, 2026) hubo una pregunta de estados: "explique el estado X: de
> dónde viene, a dónde va y qué hace la máquina virtual / el SO", o "cuántos estados tiene un proceso de N hilos".

## Proceso (definición de la cátedra)
> "Una unidad de actividad que se caracteriza por la ejecución de una secuencia de instrucciones, un **estado
> actual** y un conjunto de **recursos** del sistema asociados."

- Un proceso es **un programa en ejecución**: contiene programa, entradas/salidas y estado.
- **Cooperantes**: interactúan entre sí. **Independientes**: no necesitan información de otros.
- El SO guarda todo lo que sabe del proceso en el **BCP** (bloque de control de proceso): PID, estado, contador de
  programa, registros de CPU, espacio de direcciones, prioridad, recursos asignados (archivos, sockets), dueño,
  permisos, señales pendientes.

## Estados de un proceso
![[img/estados_proceso.jpg]]
*Filmina "Estados" de la Introducción.*

**Modelo de 3 estados:** Listo, En ejecución, Bloqueado.

**Modelo de 5 estados** (el de la filmina):

| Estado | Qué significa |
|---|---|
| **New / Nonato** | Se está creando; existe, pero el SO todavía no lo administra |
| **Ready / Preparado** | Tiene todo para ejecutar; espera que el procesador quede libre |
| **Running / Activo** | Se está ejecutando en un procesador (en monoprocesador, uno solo a la vez) |
| **Waiting / Bloqueado** | Espera un evento: fin de E/S o una señal de sincronización |
| **Terminated / Muerto** | Terminó, o el SO detectó un error fatal |

Inactivos (con *swapping*): **suspendido-bloqueado** (sigue esperando su evento) y **suspendido-programado**
(listo, pero fuera de memoria).

## Hilo
- Permite que una aplicación haga **varias tareas a la vez**. Los hilos de un proceso **comparten** memoria, archivos
  abiertos y autenticación.
- **Propio de cada hilo**: contador de programa, **pila**, estado de la CPU (registros). El proceso sigue vivo
  mientras haya al menos un hilo activo.
- Un hilo tiene: estado, contexto del procesador, pila de ejecución, almacenamiento estático para sus variables y
  acceso a los recursos de la tarea.

**Por qué hilos y no procesos** (filmina "Ventajas"):
1. Crear un hilo es ~**10 veces** más rápido que crear un proceso.
2. Terminar un hilo es más rápido: se libera contexto y pila, no un BCP entero.
3. Cambiar entre hilos del mismo proceso es mucho más barato (no hay *context switch* de proceso ni *overhead* del
   *dispatcher*).
4. Los hilos se comunican **sin invocar al núcleo** (comparten memoria). Los procesos necesitan al SO.

## Cambios de estado de un hilo (respuesta tipo parcial)
![[img/estados_hilo.jpg]]
*Filmina "Estados de un hilo": el scheduler mueve entre Ready to run y Running.*

| Transición | De dónde viene → a dónde va | Qué hace la JVM / SO |
|---|---|---|
| **Creación** | Se crea (`new Thread`) → **listo** al hacer `start()` | Le asigna su propio contador, registros y pila, y lo pone en la **cola de listos** |
| **Listo para ejecutar** | Viene de **creado**, de **bloqueado** (al recibir la señal) o de **ejecución** (le quitaron la CPU) → va a **ejecución** | Espera en la cola de listos hasta que el planificador le da CPU |
| **Bloqueo** | Viene de **ejecución** → **bloqueado** | El hilo espera un suceso; se guardan sus registros, PC y pila; la JVM toma otro hilo de la cola de listos |
| **Desbloqueo** | Viene de **bloqueado** → **listo** | Cuando ocurre el suceso (señal de desbloqueo), pasa a la cola de listos. **Quien maneja el cambio es la JVM** |
| **Terminación** | Viene de **ejecución** → **muerto** | Se liberan contexto y pilas; si no quedan referencias, el GC lo destruye |

> [!tip] Comentario real del profe
> Ante "listo viene de bloqueado", el profe anotó: *"¿Y si fue recientemente creado?"*. Siempre nombrar **todos**
> los orígenes posibles.

Estados de un hilo en Java (los de tu respuesta de 10/10 en el 1.er parcial 2026): **New, Runnable (ready to
run), Running, Blocked, Waiting, Sleeping (timed waiting), Dead**. → [[40 Java - hilos, ciclo de vida, interrupt, sleep, join]]

## "¿Cuántos estados tiene un proceso de N hilos con E estados cada uno?"
Es **combinatoria**: cada hilo puede estar en cualquiera de sus estados independientemente, así que hay **E^N**
estados globales.

| Pregunta de parcial | Respuesta |
|---|---|
| 2 hilos con 2 estados | **2² = 4** (respuesta de la cátedra) |
| 2 hilos con 3 estados | **3² = 9** |
| 4 hilos con 3 estados | **3⁴ = 81**. ⚠️ En un parcial el profe anotó "12"; si sale, explicar el razonamiento E^N |

**Ejemplo concreto** (2 hilos, estados {listo, ejecutando}): (L,L), (L,E), (E,L), (E,E) = 4. Esto es exactamente un
**sistema de transición de estados**: los nodos son los estados globales y las aristas, las acciones atómicas
→ [[14 Corrección, testing y modelado]].

## Multiprogramación, multiprocesamiento, distribuido
- **Multiprogramación**: varios procesos en **un** procesador (se intercalan; concurrencia sin paralelismo).
- **Multiprocesamiento**: varios procesos en un **multiprocesador** (SMP: varios procesadores comparten memoria).
- **Procesamiento distribuido**: varios procesos en **varias computadoras**.

La concurrencia aparece en los tres, y también en un solo procesador: los problemas vienen de que **la velocidad
relativa de los procesos no se puede predecir**.

## 🎤 Preguntas de coloquio
- Explique el estado *bloqueado* de un hilo: de dónde viene, a dónde va, qué hace la JVM.
- ¿Qué tiene propio un hilo y qué comparte con los otros hilos del proceso?
- ¿Por qué es más barato un hilo que un proceso? Dé las cuatro razones.
- ¿Cuántos estados globales tiene un proceso de 2 hilos con 3 estados cada uno? ¿Por qué?
- ¿Qué guarda el BCP?
