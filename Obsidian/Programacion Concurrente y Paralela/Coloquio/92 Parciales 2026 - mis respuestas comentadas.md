---
tags: [pcyp, coloquio, parciales]
creado: 2026-11-26
---
# 📝 Parciales 2026: mis respuestas comentadas
↩ [[00 Índice Coloquio PCyP]] · banco completo: [[90 Banco de preguntas de coloquio]]

PDFs (impresos desde el aula): `/mnt/hdd0/Facultad/Programacion_Concurrente_y_Paralela/Parciales/`
`PRIMER PARCIAL ... 2026_ Revisión del intento _ NVA.pdf` y `SEGUNDO PARCIAL ... 2026_ Revisión del intento _ NVA.pdf`.

Formato: la pregunta, **mi respuesta resumida**, y 💡 lo que conviene agregar en el coloquio (oral = más completo).

## 1.er parcial — martes 29/09/2026 — **10/10** (37 min)
1. **¿Qué problemas surgen si no se protege una sección crítica? Ejemplo.**
   Condición de carrera: x = 2, dos procesos hacen x++ (leer, incrementar, escribir); los dos leen 2 y queda x = 3 en
   vez de 4. 💡 Nombrar también **inconsistencia de datos** y **violación de invariantes**. → [[03 Problemas de la concurrencia - carrera, sección crítica, atomicidad]]
2. **¿Qué pasa si se llama `run()` en vez de `start()`?**
   `run()` lo ejecuta **el mismo hilo que llama** (secuencial, no hay hilo nuevo). `start()` crea el hilo de
   ejecución y la JVM llama a `run()` en él, concurrente con el main. 💡 Llamar `start()` dos veces lanza
   `IllegalThreadStateException`. → [[40 Java - hilos, ciclo de vida, interrupt, sleep, join]]
3. **¿Por qué distintas corridas con acciones no atómicas dan distintos resultados?**
   Las no atómicas están hechas de atómicas; el resultado depende del **interleaving**, que no es determinista.
   Puede andar 1000 veces y fallar la 1001. 💡 Respuesta de cátedra: **"problemas de carrera"**.
4. **Estados de un hilo.**
   New, Blocked, Waiting, Sleeping, Ready to run, Running, Dead (con explicación de cada uno). → [[02 Estados de procesos e hilos]]
5. **Defina RdP y qué significa grafo bipartito.**
   Dos tipos de nodos (plazas y transiciones); los arcos van **siempre** de plaza a transición o de transición a
   plaza, nunca entre dos del mismo tipo; los tokens sensibilizan transiciones. 💡 Agregar la tupla **(P, T, Pre,
   Post, M₀)**. → [[20 Redes de Petri - definición, disparo, ecuación de estado]]
6. **Dos limitaciones de la verificación automática.**
   (1) No se puede saber si un programa termina (no computable). (2) El testing prueba presencia, no ausencia, de
   errores. ⚠️ **Comentario del profe: "La segunda corresponde al testing."** Mejor segunda respuesta: **verifica el
   modelo, y el modelo tiene que ser correcto**. → [[14 Corrección, testing y modelado]]
7. **¿Cómo ayudan los locks a prevenir carreras?** Exclusión mutua: un solo hilo a la vez en la sección crítica.
   💡 Mencionar `lock()`/`unlock()` en `finally`, y que todos los accesos al dato deben usar **el mismo** lock.
8. **Acciones de `wait()`.** Se llama dentro de la sección crítica; el hilo **libera el lock**, pasa a waiting;
   otro debe despertarlo con `notify()`; después **compite de nuevo** por el lock. 💡 La liberación del lock y la
   suspensión son **atómicas**; usar siempre `while (!condicion) wait();`. → [[41 Java - synchronized, wait-notify, Locks, Condition]]
9. **¿Cómo se protegen los recursos compartidos?** Con secciones críticas (exclusión mutua).
10. **En una máquina de Mealy, ¿con qué se relaciona la salida?** Con la **entrada y el estado actual**. (En Moore:
    solo con el estado.) → [[11 Autómatas - finitos, Mealy, Moore, pila, Turing]]

## 2.º parcial — martes 03/11/2026 — **10/10** (38 min)
1. **¿Vivacidad y ausencia de deadlock se mantienen al aumentar el marcado?** **No.** 💡 Explicar: con más tokens se
   puede habilitar una transición que antes nunca se sensibilizaba y que lleva a un deadlock o mata a otra. (En
   cambio, **quasi-viva sí** se mantiene, y **no acotada** también.) → [[22 Propiedades de las RdP]]
2. **Relación transiciones ↔ variables de condición en un monitor.** **Biunívoca**: una cola de condición por
   transición. → [[30 Monitor de concurrencia basado en RdP]]
3. **Transiciones concurrentes (en conflicto).** Concurrentes: causalmente independientes, se pueden disparar en
   cualquier orden o a la vez. En conflicto: el disparo de una deshabilita a la otra porque no alcanzan los tokens
   (conflicto efectivo).
4. **Conflicto estructural vs. efectivo.** Estructural: una plaza con más de una transición de salida, **independiente
   del marcado**. Efectivo: hay conflicto estructural **y** un marcado que habilita a todas pero los tokens no alcanzan
   para dispararlas todas. → [[22 Propiedades de las RdP]]
5. **¿Con el grafo de marcado se determinan todas las propiedades? ¿Cómo ve si es segura?** Sí (si la red es
   acotada); es segura si **ningún** nodo del grafo tiene una componente mayor que 1. 💡 Aclarar: **si la red no es
   acotada no hay grafo finito** y se usa el árbol de cobertura, que pierde información. → [[23 Análisis - grafo de marcado, cobertura, invariantes, sifones]]
6. **¿Cuántas veces se puede disparar una transición quasi-viva?** **Al menos una vez.**
7. **Red que evoluciona solo por la condición de sensibilidad.** **Autónoma.** → [[25 RdP no autónomas y RdP con tiempo]]
8. **Tokens de plazas con arco inhibidor al disparar.** **No se afectan.**
9. **¿Qué resuelven las políticas de reactivación (entrada, waiting, cortesía)?** Administran las **prioridades
   relativas entre las colas** del monitor. 💡 Respuesta de cátedra: **"resuelven la secuencia de acceso al monitor"**. → [[06 Monitores]]
10. **RdP segura con un hilo por plaza.** Segura = como máximo 1 token por plaza ⇒ como máximo **un hilo** en cada
    estado: si la plaza es una sección crítica, se garantiza la **exclusión mutua**.

## Recuperatorios
Fueron el 17/11 (sección "Clase 17 NOVIEMBRE" del aula). Con 10/10 en los dos parciales no hacían falta.
