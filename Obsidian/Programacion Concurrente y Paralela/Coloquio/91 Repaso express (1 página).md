---
tags: [pcyp, coloquio, repaso]
---
# ⚡ Repaso express (para leer antes de entrar)
↩ [[00 Índice Coloquio PCyP]]

**Concurrencia**: es diseño, con actividades lógicamente simultáneas. **Paralelismo**: es ejecución física simultánea.
Un **proceso** tiene su propio espacio de memoria; un **hilo** comparte el heap del proceso y tiene pila propia.

**Carrera**: el resultado depende del intercalado (`x++` no es atómico). **Sección crítica**: exclusión mutua,
progreso, espera acotada y sin suposiciones de velocidad.

**Exclusión mutua**: 6 requisitos (uno a la vez, no interferir desde afuera, sin demora indefinida, entrar sin demora
si está libre, sin suponer velocidades, tiempo finito adentro). Mecanismos: `synchronized` (medio), semáforos (bajo),
monitores (alto).

**Semáforo**: P y V atómicos. Binario para exclusión mutua; contador para N recursos. En productor-consumidor el orden
de los P importa. **Monitor**: encapsula datos y operaciones con exclusión mutua automática y variables de condición.
Políticas: **SC** (Java, `while`), **SW**, **SU** (Hoare, cola de cortesía), **SX**.

**Deadlock**: esperan mutuamente (en RdP: marcado sin transiciones sensibilizadas). **Starvation** (tiempo real): no se
atiende la solicitud en el tiempo requerido. **Livelock**: responden a los cambios del otro sin avanzar. Dos locks →
tomarlos siempre en el mismo orden. Libre de deadlock para m₀ **no** implica para m > m₀.

**Estados**: proceso de N hilos con E estados = **E^N** (2 hilos × 2 estados = 4). **Testing**: no alcanza
(interleavings exponenciales). **Verificación automática**: terminación no computable; verifica el modelo.

**Chomsky**: 3 regular ↔ AF ↔ ER; 2 libre de contexto ↔ pila; 1 ↔ linealmente acotado; 0 ↔ Turing. **Mealy**: la
salida depende del estado y la entrada. **Moore**: solo del estado.

**RdP**: (P, T, Pre, Post, M₀), grafo bipartito. Sensibilizada si M ≥ Pre(·,t). M' = M + I·σ̄, con I = Post − Pre.
**Autónoma**: solo sensibilización. **No autónoma**: eventos o tiempo.

**Propiedades**:
- Acotada (≤ k); segura (≤ 1).
- Viva ⇒ sin deadlock (la inversa no vale); quasi-viva: se dispara ≥ 1 vez; seudo-viva = sin deadlock.
- Reversible: M₀ es home state.
- Conflicto estructural (topológico) vs **efectivo** (depende del marcado).
- Concurrentes: causalmente independientes. Persistente: un disparo no deshabilita otro.
- **Vivacidad y deadlock no se conservan al aumentar el marcado.**

**Análisis**:
- Grafo de marcado: si la red es acotada, se decide todo.
- Árbol de cobertura: ω indica no acotada; no decide vivacidad.
- **P-invariante**: yᵀI = 0, yᵀM = cte (el vector depende de la estructura; la constante, de M₀).
- **T-invariante**: Ix = 0, un ciclo que vuelve al mismo marcado.
- **Sifón**: si se vacía, muere. Commoner: en libre elección, viva ⇔ todo sifón contiene una trampa marcada.

**Tipos**: ordinaria/generalizada, pura (sin auto-bucles), coloreada (plegado), con **inhibidores** (no modifican tokens; Turing-completa), prioridades. **Máquina de estados**: 1 entrada y 1 salida por transición. **Grafo de eventos**: 1 entrada y 1 salida por plaza, sin conflictos. **Libre elección**.

**RdPT**: intervalo [α, β] por transición (EFT, LFT); tiempo de **sensibilización** (disparo atómico); semántica débil o
fuerte; estado = (M, I); si se desensibiliza, el reloj se reinicia.

**Monitor con RdP**:
- Una cola por transición (**biunívoca**).
- Si está sensibilizada, dispara; si no, espera.
- m = Vs ∧ Vc; si m ≠ 0, la Política elige y le pasa el monitor.
- Con tiempo: si es antes de α, liberar el mutex y dormir.
- Agnóstico a la red; P-invariantes verificados en cada disparo y T-invariantes por regex en el log.

**Hilos**: Caso 1, conflicto → 1 hilo antes y 1 por invariante. Caso 2, join → tantos hilos como tokens simultáneos.
RdP segura con un hilo por plaza ⇒ exclusión mutua.

**Java**:
- `start` ≠ `run`. Estados: NEW, RUNNABLE, BLOCKED, WAITING, TIMED_WAITING, TERMINATED.
- `wait` libera el lock; `sleep` no.
- `interrupt` es cooperativo. Daemon: la JVM no lo espera.
- `ReentrantLock` + varias `Condition`, `tryLock`, fairness. ReadWriteLock: muchas lecturas, pocas escrituras.
- Executors (`shutdown`!), ThreadFactory (`newThread`). `ThreadLocal`: una copia por hilo.

**TP Final**:
- 7 hilos. 52 marcados, viva, sin deadlock, 3-acotada.
- Aleatoria: alto riesgo cerca del 2% (estructural: T4 necesita los dos recursos).
- Priorizada: cerca del 40% (reserva de turno).
- Modelo temporal de dos carriles, con error menor al 2%.
