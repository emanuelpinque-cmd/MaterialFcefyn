---
tags: [pcyp, coloquio, tp-final, estudio]
creado: 2026-11-26
---
↩ [[00 Índice Coloquio PCyP]] · Ver también: [[30 Monitor de concurrencia basado en RdP]] · [[31 Cantidad y responsabilidad de hilos]]

> [!info] Versión entregada
> Código: `~/Projects/TP-Final-Herederos-de-linus/src/` (mi versión). Informe: `docs/INFORME.pdf`. Simulador: `estudio/simulador.html`.

# TP Final — Guía de estudio (mi código)

Guía para estudiar el TP y pasarlo a la carpeta. Está en el mismo orden en que conviene defenderlo:

1. **la red** (qué modela y sus propiedades);
2. **los hilos** (cuántos y por qué);
3. **el monitor** (el corazón del TP);
4. **las políticas**;
5. **el tiempo**;
6. **cómo se verifica que todo está bien**.

Al final hay **preguntas típicas de defensa** con su respuesta.

> Consejo: transcribí a mano los recuadros marcados con ✍️. Son lo que más preguntan.

---

## PARTE 1 — La red de Petri

### 1.1 Qué modela
![[img/tp_red.png]]


Un procesador de pagos (PSP). Hay **3 transacciones** circulando siempre y cada una sigue este recorrido:

```
P0 (cola) ─T0─► P1 (admitida) ─┬─ T1 ► P2 ─T2─► P3 ─T3─┐
                               ├─ T4 ► P4 ─T5──────────┼─► P9 (salida) ─T9─► vuelve a P0
                               └─ T6 ► P5 ─T7─► P6 ─T8─┘
```

| Flujo | Transiciones | Recurso que usa |
|---|---|---|
| Tarjeta | T1 → T2 → T3 | **P7** (gateway) |
| Alto riesgo | T4 → T5 | **P7 y P8** (los dos a la vez) |
| Transferencia | T6 → T7 → T8 | **P8** (antifraude) |

**P7 y P8 son recursos**, no estados de una transacción: tienen 1 token cuando están libres.

### 1.2 Matriz de incidencia ✍️

**C[plaza][transición] = lo que pone − lo que saca.** Ejemplo, la columna de T4:

- P1 → −1 (toma la transacción)
- P7 → −1 (toma el gateway)
- P8 → −1 (toma el antifraude)
- P4 → +1 (la transacción pasa a "alto riesgo")

Con la matriz alcanzan **dos fórmulas** para manejar cualquier red:

| Pregunta | Fórmula |
|---|---|
| ¿`t` está sensibilizada? | `M + C·σ ≥ 0` (σ = vector de disparo con un 1 en `t`; ninguna plaza queda negativa) |
| Disparar `t` | `M' = M + C·σ` |

En el código: `matrixMult(incidence, firing)` hace `C·σ`, `vectorSum` suma el marcado y `valid` revisa que no
haya negativos.

**Por qué importa:** como todo sale de la matriz, el monitor **no necesita saber** qué es T1 o qué es P7. Si se
cambia la matriz, se cambia la red. Eso es "monitor agnóstico".

### 1.3 Propiedades ✍️
![[img/tp_espacio_estados.png]]


| Propiedad | Valor | Por qué |
|---|---|---|
| Acotada | Sí, 3-acotada | La red es conservativa: hay P-invariantes que cubren todas las plazas |
| Segura | **No** | P0, P1 y P9 pueden tener las 3 transacciones juntas |
| Deadlock | No hay | En los 52 marcados alcanzables siempre hay algo sensibilizado |
| Viva | Sí | Desde cualquier marcado, cualquier transición puede volver a dispararse |
| Reversible | Sí | Siempre se puede volver al marcado inicial |

Definiciones para decir en voz alta:
- **Acotada:** ninguna plaza puede tener infinitos tokens.
- **Segura:** ninguna plaza tiene más de 1 token.
- **Deadlock:** un marcado alcanzable sin ninguna transición sensibilizada.
- **Viva:** no hay transiciones que, a partir de cierto momento, queden muertas para siempre.

Cómo se calcularon: con PIPE y con nuestro programa `PnSimulation`.
1. Lee el `.xml` de PIPE y arma la red con objetos (`Place` y `Transition` con referencias).
2. Recorre **todos los caminos posibles** desde el marcado inicial con BFS (árbol de alcanzabilidad, uniendo los
   marcados repetidos).
3. Sobre ese grafo verifica cada propiedad:
   - **Deadlock:** ¿hay un estado sin salidas?
   - **Viva:** para cada transición, ¿desde todo estado puedo llegar a uno donde se dispare? Se hace con una
     búsqueda hacia atrás.
   - **Acotada:** si un marcado nuevo "cubre" a uno de sus ancestros (≥ en todo y > en alguna plaza), la
     secuencia se puede repetir infinitamente y la red no es acotada.

### 1.4 Invariantes ✍️
![[img/tp_invariantes.png]]


**P-invariantes** (sumas de tokens que nunca cambian):

| | Ecuación | Significa |
|---|---|---|
| PI1 | P2 + P3 + P4 + P7 = 1 | El gateway lo usa **una sola** transacción o está libre → **exclusión mutua** |
| PI2 | P4 + P5 + P6 + P8 = 1 | El antifraude lo usa **una sola** transacción o está libre → **exclusión mutua** |
| PI3 | P0 + P1 + … + P6 + P9 = 3 | Las 3 transacciones nunca se crean ni se pierden |

**Consecuencia clave:**
- Alto riesgo (P4) aparece en PI1 y en PI2, así que cuando corre **excluye a los otros dos**.
- Tarjeta y transferencia **pueden correr en paralelo**, porque usan recursos distintos.

**T-invariantes** (secuencias de disparos que dejan la red como estaba):

| | Secuencia | Significa |
|---|---|---|
| TI1 | T0 T1 T2 T3 T9 | Una transacción por tarjeta, de punta a punta |
| TI2 | T0 T4 T5 T9 | Una de alto riesgo |
| TI3 | T0 T6 T7 T8 T9 | Una transferencia |

---

## PARTE 2 — Cantidad de hilos ✍️
![[img/tp_hilos.png]]


**Regla del paper de la cátedra:**
- **Caso 1, conflicto:** si los invariantes comparten un tramo y después se separan, va un grupo de hilos para el
  tramo anterior al conflicto y después **un hilo por invariante**.
- **Caso 2, join:** si los invariantes se juntan, después del join hay **tantos hilos como tokens simultáneos**
  puede haber en esa plaza.

Aplicado a nuestra red:

| Grupo | Transiciones | Hilos | Justificación |
|---|---|:---:|---|
| Admisión | T0 | 3 | Antes del conflicto en P1; P0 puede tener 3 tokens |
| Tarjeta | T1 T2 T3 | 1 | Un hilo por invariante; por PI1 nunca hay 2 tarjetas a la vez |
| Alto riesgo | T4 T5 | 1 | Un hilo por invariante; P4 ≤ 1 |
| Transferencia | T6 T7 T8 | 1 | Un hilo por invariante; por PI2 nunca hay 2 a la vez |
| Liquidación | T9 | 3 | Después del join en P9; P9 puede tener 3 tokens |
| **Total** | | **9** | |

**Si preguntan "¿y si pongo 7?":** no es lo mismo, aunque los tiempos den parecido. Con 1 solo hilo de
admisión, cuando P0 tiene 3 tokens dos de ellos esperan **por falta de hilo**, no por la red: el modelo de hilos
ya no corresponde a las cotas de P0 (3) y P9 (3). La cátedra dice que son 9.

**"¿Qué pasa si saco o agrego hilos en una sección?"** ✍️
- Menos de 3 en admisión o liquidación → hay tokens sin hilo que los lleve (se pierde concurrencia).
- Más de 3 → los de más quedan dormidos para siempre en su cola (sobran).
- 2 hilos de tarjeta → el segundo siempre bloqueado (PI1: nunca hay 2 tarjetas a la vez).
- 1 hilo para varios flujos → el hilo elegiría el camino en P1, que es trabajo de la política, y se pierde el
  paralelismo tarjeta/transferencia.

**Si preguntan "¿por qué 9 si nunca trabajan todos?":** porque cada tramo se dimensiona para **su peor caso**.
Hay marcados con los 3 tokens en P0 (hacen falta 3 admisores) y otros con los 3 en P9 (hacen falta 3
liquidadores). Con 9 hilos, **ningún token espera por falta de hilo**: solo espera a que la red lo permita.

---

## PARTE 3 — El monitor (lo más importante)

### 3.0 Clases activas ("vivas") y pasivas ✍️ (¡la preguntan!)

- **Activa / viva** = tiene **hilo propio**: implementa `Runnable` o extiende `Thread`. Es lo primero que se dio
  en la materia: "cómo darle vida a una clase".
- En el TP: **`Worker`** (implementa `Runnable`; `new Thread(worker)` × 9) y **`Main`** (corre en el hilo `main`).
- **Pasivas:** todas las demás. **El `Monitor` NO es una clase viva**: no tiene hilo; su código lo ejecutan los
  Workers cuando llaman a `fireTransition`. (Un grupo contestó "el monitor" y lo bocharon.)

### 3.1 Las piezas ✍️
![[img/tp_clases.png]]
![[img/tp_secuencia.png]]
*Diagramas de clases y de secuencia del TP (docs/diagramas).*


Dibujo típico de la cátedra: el monitor es una habitación con una sola puerta.

```
                   ┌──────────────── MONITOR ─────────────────┐
  hilos que   ──►  │ [cola de entrada]  ──► (1 hilo adentro)   │
  llegan           │                                           │
  (entry)          │  waitings[T0] ... waitings[T9]            │
                   │  (colas de condición: hilos dormidos)     │
                   └───────────────────────────────────────────┘
```

| Pieza | En tu código | Qué hace |
|---|---|---|
| Cola de entrada | `Semaphore entry = new Semaphore(1, true)` | Deja entrar **de a uno**. `true` = justo (FIFO) |
| Colas de condición | `Semaphore[] waitings`, una por transición, arrancan en 0 | El hilo que no puede disparar `t` duerme en `waitings[t]` |
| `waitingCount[t]` | `int[]` | Cuántos hilos duermen en `waitings[t]` |
| Red | `PetriNet pn` | Dice si `t` está sensibilizada, dispara, tiempos |
| Política | `Policy policy` | **Solo** elige a qué cola despertar después de disparar |
| Log | `Logger logger` | Anota cada disparo (adentro del monitor: orden real) |

Semáforo inicializado en 0 = cola: `acquire()` → me duermo; `release()` → despierto a uno.

**¿Por qué semáforos?** ✍️ Porque el semáforo **no tiene dueño**: el que dispara hace `release()` en la cola
elegida y **el despertado sigue con ese permiso** sin que yo suelte el `entry`. Es el **paso de testigo**. Con un
lock (`synchronized`, `ReentrantLock`) solo lo puede soltar el que lo tomó y el despertado vuelve a competir.

### 3.2 `fireTransition` paso a paso ✍️ (tu código)

```java
public boolean fireTransition(int transition){
try{
entry.acquire();                                   // (1) cola de entrada
while(true){
if(!pn.isEnabled(transition))                      // (2) la RED decide (no la política)
{
    waitingCount[transition]++;                    // (3) me anoto ANTES de soltar
    entry.release();
    waitings[transition].acquire();                //     duermo en mi cola de condición
    waitingCount[transition]--;                    //     me despertaron: ya tengo el entry
}else{
long remaining = pn.remainingTime(transition);
if(remaining>0)                                    // (4) temporal y falta tiempo
{
    entry.release();
    Thread.sleep(remaining);                       //     duermo AFUERA
    entry.acquire();                               //     vuelvo por la cola de entrada
}else{
pn.fire(transition);                               // (5) disparo (+ P-invariantes)
logger.logFiring(transition);
boolean[] candidates = new boolean[pn.nT];         // (6) Signal and Exit
for(int t=0;t<pn.nT;t++){
    candidates[t] = waitingCount[t]>0 && pn.isEnabled(t);   // m = Vs AND Vc
}
int chosen = policy.choose(candidates);            //     ÚNICA vez que se usa la política
logger.logDecision(candidates, chosen);
if(chosen>=0){
    waitings[chosen].release();                    //     le paso el entry al despertado
    return true;
}
entry.release();                                   //     nadie para despertar
return true;
}
}
}
}catch(InterruptedException e){                    // (7) fin de la ejecución
Thread.currentThread().interrupt();
return false;
}
}
```

1. Espero mi turno en la cola de entrada.
2. **Le pregunto solo a la red.** Si `t` está sensibilizada se dispara **sin consultar a nadie** (así lo pide
   la cátedra).
3. Si no está sensibilizada: me anoto en `waitingCount`, suelto el `entry` y duermo en `waitings[t]`. Cuando me
   despiertan **ya tengo el `entry`**, así que vuelvo al `while` y pregunto de nuevo.
4. Si es temporal y todavía no pasó α: duermo lo que falta **fuera del monitor** y vuelvo a hacer la fila.
5. Disparo. Adentro de `pn.fire` se verifican los P-invariantes.
6. **Signal and Exit** con la política (ver 3.3).
7. Si me interrumpen (terminó la ejecución) devuelvo `false` y el Worker termina.

**El `while` da como máximo 2 vueltas por encolarse** (si el semáforo tenía un permiso guardado no duerme la
primera vez, resta, y en la segunda vuelta sí duerme) **+ 1 por cada dormida por tiempo**.

### 3.3 Signal and Exit y la política ✍️

```
candidatas = sensibilizadas (Vs)  AND  con hilos esperando (Vc)     ← como el diagrama de la cátedra: m = Vs AND Vc
elegida    = policy.choose(candidatas)                              ← Politicas.cual(m)
si hay elegida → waitings[elegida].release()   y NO suelto el entry (se lo paso)
si no          → entry.release()
```

- **La política se consulta SIEMPRE que hay que señalizar** (aunque haya 1 sola candidata o ninguna), y **solo
  ahí**. Nunca antes de disparar. ← motivo de bocha de varios grupos.
- El que dispara **le pasa el `entry` en mano** al que despierta: **nadie de la cola de entrada puede colarse**,
  así que la decisión de la política se cumple sí o sí.
- Solo se despierta a quien **puede** disparar, entonces el despertado dispara en la siguiente vuelta.

### 3.4 Dos detalles que suelen preguntar ✍️

- **¿Por qué `waitingCount[t]++` antes de `entry.release()`?** Si lo hiciera después, entre soltar el `entry` y
  anotarme otro hilo podría disparar, ver 0 en mi cola y no despertarme: **señal perdida**, me quedo dormido para
  siempre.
- **¿Por qué `while` y no `if`?** Porque al despertar hay que volver a verificar (por ejemplo, si es temporal
  todavía puede faltar tiempo).

### 3.5 Por qué el monitor es agnóstico

En `Monitor.java` no aparece ningún "T4" ni "P7". Solo usa `pn.isEnabled(t)`, `pn.fire(t)`,
`pn.remainingTime(t)` y `policy.choose(...)`. **Todo lo específico de esta red vive en `NetConfig`.**

### 3.6 Tu código vs. el diagrama de la cátedra

| Cátedra | Tu TP |
|---|---|
| `GestorDeMonitor.dispararTransicion()` | `Monitor.fireTransition()` |
| `Mutex` | `entry` |
| `RdP.disparar()` / `sensibilizadas()` | `pn.fire()` / `pn.isEnabled()` |
| `Colas.quienesEstan()` / `acquire` / `release` | `waitingCount[]` / `waitings[t].acquire()` / `release()` |
| `m = Vs AND Vc` | `candidates[t] = waitingCount[t]>0 && pn.isEnabled(t)` |
| `Politicas.cual(m)` | `policy.choose(candidates)` |

---

## PARTE 4 — Las políticas

El conflicto está en **P1**: T1, T4 y T6 quieren la misma transacción. Además, T1 y T4 compiten por P7, y T4 y T6
por P8. La política **solo** decide **a qué cola despertar** después de cada disparo. La interfaz tiene un solo
método: `int choose(boolean[] candidates)`.

### 4.1 Aleatoria

Elige al azar, con igual probabilidad, entre las candidatas.

**Resultado:** tarjeta ~40–46 %, alto riesgo ~8–22 %, transferencia ~40–46 %.

**¿Por qué alto riesgo sale menos si es aleatoria?** ✍️ Porque la política sortea **entre las candidatas**, y T4
solo es candidata cuando P7 **y** P8 están libres a la vez. Tarjeta y transferencia corren en paralelo y casi
siempre alguna tiene un recurso tomado.

### 4.2 Priorizada (alto riesgo primero) ✍️

```java
if(candidates[prioritized]) return prioritized;   // T4 primero
return random.choose(candidates);                 // si no, al azar
```

**Resultado:** T4 se elige el **100 %** de las veces que es candidata (54/54, 35/35, 40/40) y alto riesgo sube
(35–54 de 200, contra 16–43 de la aleatoria).

**¿Por qué no sube más?** ✍️ (respuesta para la defensa) La política solo puede elegir a T4 **cuando T4 es
candidata**, es decir, cuando P7 y P8 están libres a la vez. Para priorizarla más habría que **retener los
recursos** para T4 antes de disparar (no dejar entrar a T1/T6 aunque estén sensibilizadas, o reservar P7/P8). Eso
es agregar una plaza de control: **modificar la red, que está prohibido**, y además sería consultar la política
antes de disparar, que la cátedra marca como error.

**Lo que se hizo antes y se sacó:** había un `requested[]` + `mustYield` que hacía ceder a T1/T6 mientras alguien
pedía T4 (daba ~92 % alto riesgo). Se sacó porque consultaba la política **antes** de disparar y retenía recursos,
justo lo que la cátedra marca como error.

---

## PARTE 5 — El tiempo

T2, T3, T5, T7 y T8 son **temporales**, con intervalo `[α, ∞)`:

| T2 | T3 | T5 | T7 | T8 |
|:--:|:--:|:--:|:--:|:--:|
| 120 ms | 120 ms | 150 ms | 120 ms | 120 ms |

**Cómo se implementa (en `PetriNet`):**
- `enabledSince[t]` = desde cuándo está sensibilizada. En cada disparo (`updateTimes`): si pasó a sensibilizada,
  o es la que se disparó y sigue sensibilizada → "ahora"; si dejó de estarlo → 0.
- `remainingTime(t) = α − (ahora − enabledSince[t])`.
- El hilo duerme ese tiempo **fuera del monitor**. **Ahí está el paralelismo real:** mientras tarjeta "procesa"
  en T2, transferencia puede estar en T7.

### Análisis analítico ✍️

```
T_total ≈ max( n_tarjeta·(α2+α3), n_transferencia·(α7+α8) ) + n_altoRiesgo·α5
```

- Tarjeta y transferencia van **en paralelo**, por eso se toma el `max`.
- Alto riesgo va **solo**, porque toma ambos recursos, por eso se **suma**.
- Ejemplo: 92 / 16 / 92 → `max(92·240, 92·240) + 16·150 = 24 480 ms`. Medido: **24 540 ms**.

### Conclusiones al variar tiempos

1. **El analítico acierta** con error < 0,5 % en todas las corridas.
2. **El tiempo lo marca el flujo paralelo más lento** (+ lo que ocupa alto riesgo, que va solo).
3. Si tarjeta y transferencia tienen tiempos distintos (casos B y C), P7 y P8 nunca coinciden libres y **alto
   riesgo no se ejecuta nunca, ni con la priorizada**: inanición por tiempos. Muestra el límite de una política
   que solo elige a quién despertar.
4. La priorizada **no cambia la duración** (~25 s igual que la aleatoria): solo gana cuando T4 compite.
5. Con los tiempos base las dos quedan en ~25 s, dentro de los 20–40 s pedidos.

---

## PARTE 6 — Cómo se verifica que todo está bien

| Qué | Cómo | Dónde |
|---|---|---|
| P-invariantes (req. 12) | Después de **cada** disparo se calcula `y·M` y se compara con la constante. Si falla, excepción y se aborta | `PetriNet.checkPlaceInvariants()` |
| T-invariantes (req. 13) | **UNA** regex sobre el log de disparos | `InvariantValidator` |
| 200 invariantes | Entran exactamente 200 T0; termina al llegar a 200 T9 | `ExecutionControl` (`synchronized`) |
| Sin hilos vivos (req. 3) | `interrupt()` a todos + `join()`; se cuenta `isAlive()` | `Execution` |

### La regex ✍️

```
T0(.*?)(?:T1(.*?)T2(.*?)T3|T4(.*?)T5|T6(.*?)T7(.*?)T8)(.*?)T9
```

- Los **grupos lazy `(.*?)`** atrapan lo que otros hilos dispararon en el medio, porque los invariantes se
  **intercalan** en el log.
- *Lazy* = la coincidencia más corta posible, para no "comerse" otro invariante entero.
- Algoritmo: buscar coincidencias → reemplazar cada una por **sus grupos** → repetir hasta que no haya más →
  **si no sobró nada, el log está formado solo por invariantes completos.**
- **Prueba que hacen los profes:** corrompen el log (borran una transición) y vuelven a correr el validador:
  tiene que **fallar**. Probalo: `java -cp bin InvariantValidator <log_corrupto>` → `ERROR - transitions left
  over: ...`.

### La finalización

- `ExecutionControl.canStart(0)` reserva un cupo para cada T0, así que entran **exactamente 200**. Cuando no
  quedan cupos, los hilos de admisión terminan.
- `fired(9)` cuenta los T9; al llegar a 200 hace `notifyAll()` y despierta a `main` (que esperaba en
  `waitForEnd()`). `main` interrumpe a todos (los que esperan en el monitor salen por `InterruptedException` →
  `fireTransition` devuelve `false` → `alive = false`) y hace `join`.

---

## PARTE 7 — Mapa de clases (para el diagrama)

Todo está en `src/` (sin paquetes).

| Clase | En una línea |
|---|---|
| `NetConfig` | Los datos de **esta** red: matriz, marcado, invariantes, tiempos, hilos, regex |
| `PetriNet` | Red genérica: sensibilizar, disparar (`M + C·σ`), tiempos, verificar P-invariantes |
| `MonitorInterface` / `Monitor` | `fireTransition`: entry + colas de condición + Signal and Exit |
| `Policy` / `RandomPolicy` / `PriorityPolicy` | A qué cola despertar (solo después de disparar) |
| `Worker` | **Clase activa**: hilo que repite su secuencia de transiciones |
| `ExecutionControl` | 200 invariantes y aviso de fin (`synchronized`, `wait/notifyAll`) |
| `Logger` | Log de disparos y decisiones |
| `InvariantValidator` | Regex de T-invariantes |
| `Execution` | Arma una ejecución completa y saca las estadísticas |
| `Main` / `MultipleRuns` / `TimeAnalysis` | Puntos de entrada (`Main` = hilo principal) |

---

## PARTE 8 — Preguntas típicas de defensa

**¿Qué clases son vivas/activas?** `Worker` (implementa `Runnable`) y `Main` (hilo principal). El `Monitor` es
pasivo.

**¿Cuándo se llama a la política?** Solo después de disparar, para elegir a qué cola de condición despertar
(`m = Vs AND Vc`). Siempre que hay que señalizar, no solo cuando hay conflicto. Nunca antes de disparar: una
transición sensibilizada se dispara sin consultar a nadie.

**¿Qué es un monitor?** Un objeto que encapsula datos compartidos y garantiza exclusión mutua (un solo hilo
dentro), con colas de condición para que los que no pueden avanzar esperen dormidos, sin espera activa.

**¿Signal and Exit vs. Signal and Continue?**
- **Signal and Exit:** el que señaliza sale enseguida y el despertado toma el monitor **sin que nadie se cuele**.
- **Signal and Continue:** el que señaliza sigue adentro, y el despertado vuelve a competir por entrar.

**¿Por qué semáforos?** Porque no tienen dueño: permiten el paso de testigo.

**¿Qué es la espera activa y cómo la evitan?** Un hilo preguntando en bucle si ya puede avanzar, gastando CPU. El
hilo **duerme** en `waitings[t]` (semáforo en 0) hasta que otro lo despierta.

**¿Puede haber deadlock en el programa?**
- La red no tiene deadlock (52 marcados, PIPE dice "Deadlock: false").
- El monitor no pierde señales: `waitingCount++` va antes de soltar el `entry`, y siempre que alguien dispara se
  despierta a una candidata o se libera el `entry`.
- Todas las corridas terminaron bien.

**¿Qué pasa si se viola un P-invariante?** `PetriNet` lanza una excepción, el Worker la atrapa y llama a
`control.abort()`, y `main` interrumpe a todos.

**¿Por qué las temporales duermen fuera del monitor?** Si durmieran adentro bloquearían a todos durante α y no
habría paralelismo.

**¿Por qué la priorizada no da 100 % alto riesgo?** Ver 4.2: solo puede priorizar cuando T4 es candidata; para
más habría que modificar la red.

**¿Se modificó la red?** No. Es la del enunciado.

**¿Qué cambiaría para otra red?** Solo `NetConfig`.

---

## PARTE 9 — Simulador visual (`estudio/simulador.html`)

Abrilo con doble clic; corre en el navegador. Muestra la red (izquierda) y el monitor como en la cátedra
(derecha): **pelotitas = hilos**, **cuartos = colas**. Usa el mismo algoritmo que tu `Monitor.java`.

| Cuarto | Qué significa |
|---|---|
| Cola de entrada | Hilos esperando el `entry` (`entry.acquire()`) |
| Círculo "dentro" | El único hilo que tiene el `entry` |
| `waitings[Tx]` | Cola de condición de cada transición (`waitingCount[x]` = cuántas pelotitas hay) |
| Durmiendo por α | Hilos que esperan el tiempo de una temporal, **fuera** del monitor |
| Afuera / terminados | Hilos volviendo de `fireTransition` o que ya terminaron |

Ejercicios:
1. **Acciones/s = 1 y "Paso".** Seguí un disparo completo: entra a la cola → toma el `entry` → si no puede, va a
   `waitings[t]` → si puede, dispara y le **pasa** el `entry` a una pelotita de una cola de condición.
2. **Política priorizada.** En "Últimas decisiones" mirá que cuando T4 está entre las candidatas, siempre se
   elige T4.
3. **Cambiá los α** y usá **"Hasta el final"** para comparar duraciones y repartos.

> Limitación: es un modelo didáctico, no los hilos reales. El simulador deja a alto riesgo casi sin ejecutar
> (1–3 de 200), porque sus tiempos son exactos y tarjeta y transferencia quedan perfectamente sincronizadas (como
> los casos B y C del análisis temporal). En Java, el ruido de planificación las desincroniza y alto riesgo entra
> más veces. Los números oficiales son los del programa Java.

---

## Hoja resumen (para el último repaso)

```
RED       M' = M + C·σ      sensibilizada ⇔ M + C·σ ≥ 0
PROPIED.  52 estados · 3-acotada · no segura · sin deadlock · viva · reversible
P-INV     P2+P3+P4+P7=1 (gateway)   P4+P5+P6+P8=1 (antifraude)   P0+..+P6+P9=3
T-INV     T0 T1 T2 T3 T9 · T0 T4 T5 T9 · T0 T6 T7 T8 T9
HILOS     3 (T0) + 1 + 1 + 1 + 3 (T9) = 9      conflicto P1 → 1 por invariante; join P9 → 3
VIVAS     Worker (Runnable) y Main · el Monitor es PASIVO
MONITOR   entry justo (entrada) · waitings[t] (condición) · waitingCount++ antes de soltar · Signal and Exit
          sensibilizada → se dispara sin consultar a nadie · semáforo = paso de testigo
TIEMPO    duerme FUERA · T ≈ max(tarjeta, transferencia) + alto riesgo
POLÍTICAS SOLO después de disparar: choose(Vs AND Vc) · aleatoria · priorizada (T4 si es candidata)
VERIFIC.  P-inv tras cada disparo · regex lazy sobre el log · 200 invariantes · 0 hilos vivos
```
