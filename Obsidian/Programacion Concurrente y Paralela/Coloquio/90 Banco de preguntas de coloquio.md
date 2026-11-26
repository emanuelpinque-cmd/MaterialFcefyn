---
tags: [pcyp, coloquio, preguntas]
---
# 🎤 Banco de preguntas de coloquio (con respuesta corta)
↩ [[00 Índice Coloquio PCyP]]

> Incluye las preguntas reales de los parciales 2026 (detalle en [[92 Parciales 2026 - mis respuestas comentadas]]), las de parciales 2020-2023 (sección G) y de los bancos de la cátedra (archivos `preguntas_*.md`).
> Para estudiar: tapar la respuesta (las respuestas están en los *callouts* plegables) y contestar en voz alta.

## A. Concurrencia general y Java
1. **¿Qué problemas surgen si no se protege una sección crítica? Ejemplo.**
   > [!success]- Respuesta
   > Condiciones de carrera: el resultado depende del intercalado. Con `x=2`, dos hilos hacen `x++`, los dos leen 2 y
   > escriben 3: queda 3 en vez de 4 (*lost update*). → [[03 Problemas de la concurrencia - carrera, sección crítica, atomicidad]]
2. **¿Qué pasa si se ejecuta `run()` en vez de `start()`?**
   > [!success]- Respuesta
   > `run()` se ejecuta en el hilo llamador, de forma secuencial: no hay concurrencia. `start()` crea un hilo nuevo que
   > ejecuta `run()` concurrentemente.
3. **¿Por qué distintas corridas con acciones no atómicas dan distintos resultados?**
   > [!success]- Respuesta
   > Las acciones no atómicas se componen de acciones atómicas, y el planificador las **intercala** de forma no
   > determinista. Cada corrida es un intercalado distinto, y algunos son incorrectos.
4. **Estados de un hilo.**
   > [!success]- Respuesta
   > NEW, RUNNABLE (ready/running), BLOCKED (espera un lock), WAITING (wait/join sin tiempo), TIMED_WAITING
   > (sleep/wait con tiempo), TERMINATED. → [[40 Java - hilos, ciclo de vida, interrupt, sleep, join]]
5. **Limitaciones de la verificación automática.**
   > [!success]- Respuesta
   > Indecidibilidad (problema de la parada: no se puede decidir en general si un programa termina o es correcto) y
   > explosión del espacio de estados. "El testing muestra presencia y no ausencia de errores" es una limitación del *testing*.
6. **¿Cómo ayudan los locks contra las condiciones de carrera?**
   > [!success]- Respuesta
   > Dan exclusión mutua: un solo hilo en la sección crítica, así que leer-modificar-escribir se vuelve atómico respecto
   > de los demás. También garantizan visibilidad (*happens-before*).
7. **¿Qué acciones realiza `wait()`?**
   > [!success]- Respuesta
   > Libera el lock, pone al hilo en el wait set (WAITING) y, al ser notificado, el hilo compite por el lock y retorna
   > cuando lo obtiene. Se llama dentro de `synchronized` y en un `while`.
8. **¿Cómo se protegen los recursos compartidos?**
   > [!success]- Respuesta
   > Con secciones críticas en exclusión mutua (locks, semáforos, monitores) o sin compartir (inmutabilidad, confinamiento, mensajes).
9. **¿`sleep` libera el lock? ¿Y `wait`?**
   > [!success]- Respuesta
   > `sleep` **no** lo libera; `wait` **sí**.
10. **¿Por qué `while (!cond) wait()` y no `if`?**
    > [!success]- Respuesta
    > Java es Signal and Continue: cuando el hilo vuelve a tener el lock, la condición pudo cambiar. Además existen los
    > *spurious wakeups* y `notifyAll` despierta a hilos que esperan otras condiciones.
11. **Fair vs non-fair lock.**
    > [!success]- Respuesta
    > Fair: entra el que más espera (FIFO), sin inanición pero con menos throughput. Non-fair: sin orden, más rápido,
    > con riesgo de inanición. `tryLock()` ignora la fairness.
12. **¿Cuándo conviene un ReadWriteLock?**
    > [!success]- Respuesta
    > Cuando hay muchas lecturas y pocas escrituras. Si se escribe mucho puede ser más caro que un lock simple.
13. **¿Qué es un hilo daemon?**
    > [!success]- Respuesta
    > Un hilo de servicio: la JVM termina cuando solo quedan daemons. Se marca con `setDaemon(true)` antes de `start()`.
14. **Main, varios productores y dos daemons: ¿cuándo termina el programa?**
    > [!success]- Respuesta
    > Cuando terminan el main y todos los productores (hilos no daemon). En ese momento la JVM finaliza los daemons.

## B. Sincronización
15. **Semáforo: definición y operaciones.**
    > [!success]- Respuesta
    > Entero ≥ 0 con una cola. P: si s > 0 decrementa, si no bloquea. V: despierta a uno o incrementa. Ambas son atómicas. → [[05 Semáforos]]
16. **¿Por qué monitores y no semáforos?**
    > [!success]- Respuesta
    > Con semáforos, olvidar o invertir P y V rompe el sistema; las primitivas quedan desparramadas y mezclan exclusión
    > mutua con sincronización. El monitor encapsula los datos y las operaciones y da exclusión mutua automática.
17. **Signal and Continue vs Signal and Wait vs Signal and Urgent.**
    > [!success]- Respuesta
    > SC: el señalizador sigue y el despertado compite (Java). SW: el señalizador se bloquea y compite; el despertado
    > entra. SU (Hoare): el señalizador va a la cola de cortesía, con prioridad sobre la de entrada. → [[06 Monitores]]
18. **¿Qué resuelven las políticas de reactivación (entrada, waiting, cortesía)?**
    > [!success]- Respuesta
    > La prioridad relativa entre las colas, es decir, a quién se le da el monitor cuando se libera, para que los de la
    > cola de entrada no le ganen al hilo cuya condición ya se cumplió.
19. **¿Qué entiende por starvation en un sistema de tiempo real?**
    > [!success]- Respuesta
    > Cuando no se atienden las solicitudes de un proceso (hilo) en el tiempo que se requiere la respuesta (respuesta de
    > cátedra). → [[08 Interbloqueo (deadlock) e inanición]]
20. **¿Cómo se produce un deadlock con dos locks y cómo se evita?**
    > [!success]- Respuesta
    > A tiene X y pide Y; B tiene Y y pide X. Se evita tomando siempre los locks en el mismo orden y liberando en `finally`.
21. **Deadlock vs livelock vs inanición.**
    > [!success]- Respuesta
    > Deadlock: todos bloqueados. Livelock: activos pero sin progreso. Inanición: uno nunca obtiene el recurso.

## C. Lenguajes y autómatas
22. **En una máquina de Mealy, ¿con qué se relaciona la salida?**
    > [!success]- Respuesta
    > Con el **estado actual y la entrada**. En Moore, solo con el estado.
23. **Jerarquía de Chomsky y autómatas.**
    > [!success]- Respuesta
    > Tipo 3 regular → AF; tipo 2 libre de contexto → pila; tipo 1 sensible al contexto → linealmente acotado; tipo 0 →
    > Turing. → [[10 Lenguajes, gramáticas y jerarquía de Chomsky]]
24. **¿Qué es el estado de un autómata?**
    > [!success]- Respuesta
    > La información mínima que, junto con la entrada actual, determina la salida y el próximo estado. Resume la historia de las entradas.
25. **¿Qué describen las expresiones regulares? ¿Cómo las usó en el TP?**
    > [!success]- Respuesta
    > Los lenguajes regulares, equivalentes a los AF. En el TP se usaron para verificar los T-invariantes en el log,
    > eliminando cada invariante con grupos lazy hasta que el residuo quedara vacío. → [[12 Expresiones regulares]]

## D. Redes de Petri: definición y tipos
26. **Defina RdP. ¿Qué significa que sea un grafo bipartito?**
    > [!success]- Respuesta
    > (P, T, Pre, Post, M₀). Hay dos tipos de nodos y los arcos solo unen plaza→transición o transición→plaza, nunca del
    > mismo tipo. → [[20 Redes de Petri - definición, disparo, ecuación de estado]]
27. **¿Qué fenómenos modelan las RdP?**
    > [!success]- Respuesta
    > Concurrencia, sincronización, exclusión mutua, conflicto (elección), recursos compartidos, causalidad, secuencia y
    > tiempo (en las extensiones).
28. **¿Son adecuadas para concurrencia y sincronización? ¿Qué más permiten ver?**
    > [!success]- Respuesta
    > Sí. También permiten ver acotamiento (buffers), vivacidad, deadlock, conflictos, invariantes (conservación de
    > recursos, ciclos de trabajo) y rendimiento (con tiempo).
29. **¿Qué representa el marcado de una plaza?**
    > [!success]- Respuesta
    > Cuántas instancias de esa condición, recurso o estado hay. El marcado completo es el **estado** del sistema.
30. **¿Cómo se representa la dinámica?**
    > [!success]- Respuesta
    > Con el disparo de transiciones sensibilizadas, que cambia el marcado: M' = M + I·e_t.
31. **¿Se puede relacionar totalmente la estructura con el comportamiento?**
    > [!success]- Respuesta
    > No en general: el comportamiento depende de M₀. Hay resultados estructurales (invariantes, sifones, teorema de
    > Commoner) para clases como máquinas de estado, grafos de eventos y libre elección.
32. **RdP autónoma vs no autónoma.**
    > [!success]- Respuesta
    > La autónoma evoluciona solo por la sensibilización. La no autónoma depende además de eventos externos
    > (sincronizada) o del tiempo (temporal).
33. **¿Qué red evoluciona por los disparos de transiciones sensibilizadas *y asociadas a un evento externo*?**
    > [!success]- Respuesta
    > Una **RdP sincronizada**, que es no autónoma.
34. **¿Qué es una RdP pura? ¿Se puede convertir una impura en pura?**
    > [!success]- Respuesta
    > Pura: sin auto-bucles. Sí, se puede: se desdobla la transición del auto-bucle en dos transiciones con una plaza
    > intermedia (inicio → en_curso → fin).
35. **¿Qué caracteriza a una RdP que se comporta como máquina de estados?**
    > [!success]- Respuesta
    > Cada transición tiene **exactamente una** plaza de entrada y una de salida. Con un token, es un autómata.
36. **¿Qué caracteriza a una RdP de libre elección extendida?**
    > [!success]- Respuesta
    > Si dos transiciones comparten una plaza de entrada, **tienen el mismo conjunto** de plazas de entrada
    > (•t₁ ∩ •t₂ ≠ ∅ ⇒ •t₁ = •t₂). El conflicto se resuelve sin depender de otras plazas.
37. **¿Un grafo marcado (grafo de eventos) puede tener conflicto?**
    > [!success]- Respuesta
    > **No.** Cada plaza tiene una única transición de salida, así que no hay elección. (Si la pregunta se refiere al
    > grafo de *alcanzabilidad*, ese grafo sí muestra los conflictos de la red como bifurcaciones.)
38. **En una RdP ordinaria, ¿cuándo está sensibilizada una transición?**
    > [!success]- Respuesta
    > Cuando **cada plaza de entrada tiene al menos un token**, porque los pesos son 1.
39. **Al disparar: ¿qué pasa con los tokens de las plazas de entrada, de las de salida, de las de arcos inhibidores y de las de arcos lectores?**
    > [!success]- Respuesta
    > A las de entrada se les **resta** el peso del arco y a las de salida se les **suma**. Las de arcos **inhibidores**
    > y **lectores** **no cambian**: esos arcos solo condicionan la sensibilización.

## E. Propiedades
40. **Conflicto estructural vs efectivo.**
    > [!success]- Respuesta
    > El estructural es topológico (una plaza con varias transiciones de salida). El efectivo, además, necesita un
    > marcado en el que estén sensibilizadas y los tokens no alcancen para todas. → [[22 Propiedades de las RdP]]
41. **¿Cómo se soluciona un conflicto efectivo?**
    > [!success]- Respuesta
    > Con una **política** (prioridades, aleatoria, turnos o round-robin), con estructura (arcos inhibidores o lectores,
    > plazas de control) o con interpretación (predicados sobre datos). En el monitor, el objeto Política decide.
42. **Concurrencia, persistencia y conflicto en una RdP.**
    > [!success]- Respuesta
    > Concurrentes: sensibilizadas y causalmente independientes, se pueden disparar a la vez. Persistente: disparar una
    > no deshabilita a otra. Conflicto: disparar una deshabilita a otra.
43. **¿Cuándo se usan prioridades?**
    > [!success]- Respuesta
    > Cuando hay conflicto efectivo y se quiere un comportamiento determinado, por ejemplo priorizar un flujo como en el
    > TP, o reducir el indeterminismo.
44. **Prioridad con arco inhibidor: productor con más prioridad que el consumidor.**
    > [!success]- Respuesta
    > Arco inhibidor desde la plaza "productor esperando el recurso" hacia la transición con la que el consumidor toma
    > el recurso: el consumidor solo puede entrar si no hay productor esperando.
45. **Lo mismo con el productor de menor prioridad.**
    > [!success]- Respuesta
    > Al revés: arco inhibidor desde "consumidor esperando" hacia la transición con la que el productor toma el recurso.
46. **¿Y con un arco lector?**
    > [!success]- Respuesta
    > Sí. Se usa una plaza complementaria, como "productor NO esperando" (con token si no espera), que la transición del
    > de menor prioridad lee con un arco lector sin consumirla. Solo entra si el prioritario no espera. Es equivalente al
    > inhibidor, usando el complemento.
47. **Plaza limitada y red limitada.**
    > [!success]- Respuesta
    > Plaza k-limitada: M(p) ≤ k en todo marcado alcanzable. Red limitada: todas sus plazas lo están.
48. **¿Qué representa ω en el grafo o árbol de cobertura?**
    > [!success]- Respuesta
    > Que esa plaza puede crecer **sin límite**: la red no es acotada.
49. **¿Una RdP seudo-viva puede bloquearse totalmente?**
    > [!success]- Respuesta
    > **No.** Seudo-viva significa que en todo marcado alcanzable hay alguna transición sensibilizada, o sea, libre de
    > deadlock. Sí puede bloquearse **parcialmente**: algunas transiciones pueden morir.
50. **¿Cuántas veces se puede disparar una transición quasi-viva?**
    > [!success]- Respuesta
    > **Al menos una vez**, sin garantía de más.
51. **Si una RdP es viva, ¿se puede llegar desde una marca a cualquier otra?**
    > [!success]- Respuesta
    > **No.** La vivacidad garantiza que cada transición se puede volver a disparar, no que todos los marcados sean
    > alcanzables entre sí. Para eso hace falta reversibilidad o un home space.
52. **Si es seudo-viva y sus transiciones son quasi-vivas, ¿se garantiza llegar a cualquier marca?**
    > [!success]- Respuesta
    > **No.** Esas propiedades no aseguran que de un marcado se pueda llegar a todos ni mantener todas las funcionalidades.
53. **¿Vivacidad y ausencia de deadlock se mantienen al aumentar el marcado?**
    > [!success]- Respuesta
    > **No.** La quasi-vivacidad sí se mantiene.
54. **Home state y reversibilidad.**
    > [!success]- Respuesta
    > Mₕ es un home state si es alcanzable desde **cualquier** marcado alcanzable. Si M₀ es un home state, la red es
    > **reversible** (reinicializable). Una red cuyo marcado mₕ es alcanzable desde todos tiene un *home space*; si
    > mₕ = M₀, es reversible.
55. **¿Con un grafo de marcado se determinan todas las propiedades? ¿Cómo encuentra que la red es acotada, segura, que tiene interbloqueo o un T-invariante?**
    > [!success]- Respuesta
    > **Sí, si la red es acotada** (grafo finito).
    > - Acotada: el grafo es finito, sin ω; la cota de cada plaza es el máximo de su componente en todos los nodos.
    > - Segura: todos los componentes son ≤ 1 en todos los nodos.
    > - Interbloqueo: un nodo **sin arcos de salida**.
    > - T-invariante: un **ciclo** dirigido en el grafo que vuelve al mismo marcado; las etiquetas del ciclo forman el
    >   vector de disparos.
    >
    > Si la red no es acotada, el árbol de cobertura no decide vivacidad ni alcanzabilidad.
56. **¿La constante de un invariante de plaza depende de la marca, de la estructura o de ambas? ¿Y el invariante (componente conservador)?**
    > [!success]- Respuesta
    > El **vector** (componente conservador) depende **solo de la estructura** (yᵀI = 0). La **constante** yᵀM₀ depende
    > **del marcado inicial**.
57. **RdP segura con un hilo por plaza: ¿qué relación tiene con los hilos?**
    > [!success]- Respuesta
    > Como mucho un token por plaza, así que como mucho un hilo en cada estado o actividad: hay exclusión mutua de esa
    > actividad garantizada por el modelo.
58. **RdP con una plaza limitada que modela un buffer: ¿relación con el programa?**
    > [!success]- Respuesta
    > El buffer del programa tiene **capacidad finita** (la cota de la plaza). No hay desbordes y se puede dimensionar
    > estáticamente: es un buffer acotado.
59. **RdP acotada: ¿relación con los buffers del programa?**
    > [!success]- Respuesta
    > **Todos** los buffers o colas del programa están acotados: la memoria es finita y no crece sin control.
60. **¿Qué es un sifón y por qué importa?**
    > [!success]- Respuesta
    > •S ⊆ S•: si se vacía, queda vacío para siempre y mata transiciones, lo que puede causar deadlock. Una red de libre
    > elección es viva si y solo si todo sifón contiene una trampa marcada.

## F. Monitor con RdP y tiempo
61. **¿Cómo se relacionan las transiciones con las variables de condición en el monitor?**
    > [!success]- Respuesta
    > **Biunívocamente**: una cola de condición por transición. → [[30 Monitor de concurrencia basado en RdP]]
62. **¿Qué es m = Vs AND Vc?**
    > [!success]- Respuesta
    > Las transiciones **sensibilizadas** que además tienen **hilos esperando**. Si m ≠ 0, la política elige a quién
    > despertar; si m = 0, se libera el mutex.
63. **¿Por qué el monitor es agnóstico a la red?**
    > [!success]- Respuesta
    > Para reutilizarlo: la lógica está en las matrices de la RdP y la resolución de conflictos en la Política. Si cambia
    > la red, el monitor no cambia.
64. **Tiempo de sensibilización vs tiempo de disparo; semántica débil vs fuerte.**
    > [!success]- Respuesta
    > Sensibilización: el reloj corre mientras la transición está sensibilizada y el disparo es atómico (es la que
    > usamos, porque permite timeouts). Disparo: tiene duración y no es atómico. Débil: no está obligada a disparar
    > dentro del intervalo. Fuerte: está obligada antes de β. → [[25 RdP no autónomas y RdP con tiempo]]
65. **¿Por qué el hilo libera el mutex antes de dormir esperando α?**
    > [!success]- Respuesta
    > Para no bloquear el monitor: otros hilos tienen que poder disparar otras transiciones mientras tanto. Dormir con el
    > mutex tomado serializaría todo y podría causar deadlock.
66. **¿Cómo determinó la cantidad de hilos?**
    > [!success]- Respuesta
    > Por conflicto: un hilo antes del conflicto y uno por invariante. Por join: tantos hilos como tokens simultáneos en
    > la plaza del join (por P-invariante). → [[31 Cantidad y responsabilidad de hilos]]

## G. Preguntas reales de parciales 2020-2023 (las que se repiten)
> [!info] Fuente
> Revisiones de intento en `/mnt/hdd0/Facultad/Programacion_Concurrente_y_Paralela/Parciales/Parciales/`.
> Entre paréntesis, en qué parciales salió. La respuesta es la de la cátedra cuando la hay.

**Primer parcial**
- **¿Es factible un testing que verifique un programa concurrente?** (2020, recup. 2021)
    > [!success]- Respuesta
    > **No.** Los interleavings posibles son muchísimos (las instancias a testear crecen exponencialmente) y es muy
    > difícil razonar sobre programas concurrentes. → [[14 Corrección, testing y modelado]]
- **Si el sistema es determinístico, ¿los interleavings llevan a resultados distintos?** (2021)
    > [!success]- Respuesta
    > **No** (respuesta de cátedra; el alumno había puesto "sí").
- **Diferencia entre ejecución paralela y concurrente.** (2021)
    > [!success]- Respuesta
    > En el paralelo los dos se ejecutan al mismo tiempo; en el concurrente el interleaving puede ser cualquiera,
    > incluso el simultáneo.
- **Nodos y aristas del sistema de transición de estados.** (2020)
    > [!success]- Respuesta
    > Nodos = estados del sistema; aristas = transiciones atómicas dadas por las sentencias. Hay un estado inicial.
- **Estados de un proceso de 2 hilos con 2 estados cada uno.** (2021, recup. 2021)
    > [!success]- Respuesta
    > **4** (2²). → [[02 Estados de procesos e hilos]]
- **Precaución para incluir `wait()`.** (2021, recup. 2021)
    > [!success]- Respuesta
    > Ponerlo en `try { wait(); } catch (InterruptedException e)` (respuesta de cátedra), dentro de un bloque
    > `synchronized` y en un `while` que reevalúe la condición.
- **¿Qué ventaja tiene un monitor?** (2021)
    > [!success]- Respuesta
    > Es un patrón de alto nivel que centraliza la gestión de los hilos: exclusión mutua y sincronización en la misma
    > estructura, en vez de semáforos esparcidos por el código.
- **{aⁿbⁿ : n ≥ 1}: ¿qué gramática? ¿Lo deriva un autómata a pila?** (2020, 2021)
    > [!success]- Respuesta
    > **Tipo 2** (libre de contexto); **sí**, con un autómata a pila (apila las a y las desapila con las b).
- **{aⁿbᵐ : n ≥ 1, m ≥ 0}: ¿qué autómata?** (2021)
    > [!success]- Respuesta
    > Autómata **finito** (AFND en la respuesta de cátedra): es regular, `a+b*`.
- **{aⁿbᵐ : n ≥ 1, n ≥ m ≥ n}: ¿qué gramática?** (recup. 2021)
    > [!success]- Respuesta
    > **Tipo 1** según la cátedra.
- **¿Por qué una máquina de Turing es más potente que un autómata a pila / lineal acotado?** (2020, 2021)
    > [!success]- Respuesta
    > La MT lee **y escribe** en una cinta **infinita** y se mueve en **ambos sentidos**. El de pila solo lee la
    > entrada en un sentido y tiene una pila; el lineal acotado tiene la cinta limitada al tamaño de la entrada.
- **¿Cualquier programa puede expresarse con un autómata lineal acotado / a pila?** (2021, recup. 2021)
    > [!success]- Respuesta
    > Cualquier programa: con una **máquina de Turing**. Con un **lineal acotado**, sí si se supone memoria acotada
    > (las computadoras reales). Con un autómata **a pila, no** (no reconoce, por ejemplo, aⁿbⁿcⁿ).
- **¿Qué caracteriza a un programa reactivo?** (2020, 2021)
    > [!success]- Respuesta
    > Interactúa **permanentemente** con el ambiente; muchas veces no computa un resultado y no se requiere que termine
    > (SO, software de control). → [[13 Sistemas reactivos y dirigidos por eventos]]

**Segundo parcial**
- **Conflicto estructural vs. efectivo.** (recup. 2021, 2026)
- **Políticas de reactivación (entrada, waiting, cortesía).** (2021, 2023, 2026)
    > [!success]- Respuesta
    > Resuelven la **secuencia de acceso al monitor**.
- **¿Qué resuelven las políticas de las colas de condición?** (2021)
    > [!success]- Respuesta
    > Resuelven los **conflictos** modelados por la RdP (cuál transición disparar entre varias sensibilizadas con hilos esperando).
- **Transiciones ↔ variables de condición.** (recup. 2021, 2026)
    > [!success]- Respuesta
    > Relación **biunívoca**: una representa a la otra.
- **¿Qué función cumplen las variables de condición?** (2021, 2023)
    > [!success]- Respuesta
    > Hacer esperar a un proceso hasta que se cumpla una condición del estado del monitor, y despertar a los que
    > esperaban por ella.
- **¿Qué representa ω en el árbol de cobertura?** (recup. 2021)
    > [!success]- Respuesta
    > El marcado de una plaza que **crece indefinidamente** (un conjunto infinito de marcas).
- **Grafo de marcado: ¿determina todas las propiedades? ¿Cómo ve segura / acotada / interbloqueo / T-invariante?** (2020, 2021, 2023, 2026)
    > [!success]- Respuesta
    > Sí, si es finito. **Segura**: ningún nodo con más de 1 token por plaza. **Acotada**: el grafo es finito (k = máximo
    > que aparece). **Interbloqueo**: un nodo sin arcos de salida. **T-invariante**: un **ciclo** que vuelve al mismo
    > marcado. ⚠️ En 2023 el profe marcó: "¿Y cómo veo si es acotada en el grafo?" → hay que decirlo explícitamente.
- **Invariante de plaza (componente conservador): ¿depende de la marca, de la estructura o de ambas?** (2020, 2021)
    > [!success]- Respuesta
    > Ser componente conservador es **estructural**; la **constante** del invariante depende de la **marca inicial**.
- **¿Puede tener conflicto un grafo de marcado (grafo de eventos)?** (2020, 2021)
    > [!success]- Respuesta
    > **No**: cada plaza tiene una sola transición de entrada y una de salida.
- **¿Es posible convertir una RdP impura en pura?** (2021, recup. 2021)
    > [!success]- Respuesta
    > **Sí**, agregando una plaza y una transición que rompen el auto-lazo.
- **Arco inhibidor para dar prioridad (productor sobre consumidor o al revés).** (2020, 2021)
    > [!success]- Respuesta
    > Para que el **productor tenga más prioridad**, va un inhibidor **desde la plaza de "productor esperando" hacia la
    > transición de entrada del consumidor** (si hay un productor esperando, el consumidor no puede entrar). Al revés
    > para darle prioridad al consumidor. (En 2021 el profe marcó "justamente al revés" a quien lo puso del otro lado.)
- **¿Cómo solucionamos el conflicto efectivo?** (2023)
    > [!success]- Respuesta
    > Con una **política de prioridades** que decida el orden de disparo (en el monitor, la política).
- **Persistencia.** (2023)
    > [!success]- Respuesta
    > Una transición habilitada solo se deshabilita por su **propio** disparo; dos habilitadas se pueden disparar en
    > cualquier orden. → [[22 Propiedades de las RdP]]
- **RdP acotada ↔ buffers del programa; plaza limitada ↔ buffer.** (2020, 2023)
    > [!success]- Respuesta
    > Acotada ⇒ los buffers del programa tienen **capacidad máxima** finita (la cota de la plaza es el tamaño del buffer).
- **Home state / reversible.** (2020, 2021)
    > [!success]- Respuesta
    > Si desde cualquier marca alcanzable se puede llegar a mₕ, la red tiene **home state** mₕ. Si mₕ = m₀, la red es
    > **reversible**.
- **Si una RdP es viva, ¿se puede llegar a cualquier marca?** (2023)
    > [!success]- Respuesta
    > **No necesariamente**: viva garantiza que siempre se puede volver a disparar cada transición, no que se alcance
    > cualquier marcado (eso es reversibilidad / home state).
- **¿Qué fenómenos modelan las RdP?** (2020, 2021, 2023)
    > [!success]- Respuesta
    > Concurrencia, paralelismo, sincronización, exclusión mutua (recursos compartidos), conflictos/decisiones,
    > secuencialidad, buffers acotados.
- **¿Con qué valor se inicializa un Phaser?** (2023)
    > [!success]- Respuesta
    > Con la **cantidad de participantes** (hilos) que se registran en la fase. → [[42 Java - Semáforos, ReadWriteLock, fairness, utilidades]]
