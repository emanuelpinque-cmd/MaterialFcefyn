---
tags: [pcyp, coloquio, modulo5]
actualizado: 2026-11-26
fuente: "Teórico Introducción, Sincronización basada en memoria (Cookbook cap. 2), RdP Clase 2 (Deadlock, vivacidad) y parciales"
---
# Interbloqueo (deadlock), inanición y livelock
↩ [[00 Índice Coloquio PCyP]]

## Definiciones de la cátedra (filmina "Problemas comunes de los programas concurrentes")
- **Violación de propiedades universales** (invariantes).
- **Starvation (inanición)**: uno o más procesos quedan esperando **indefinidamente** un mensaje o la liberación de un
  recurso.
- **Deadlock**: dos o más procesos **esperan mutuamente** el avance del otro.
- **Problemas de uso no exclusivo** de recursos compartidos (condiciones de carrera).
- **Livelock**: dos o más procesos no avanzan porque **continuamente responden a los cambios de estado** del otro
  (se mueven, pero no progresan).

> [!important] Starvation "en un sistema de tiempo real" (pregunta que se repite)
> Respuesta de la cátedra: **cuando no se atienden las solicitudes de un proceso (hilo) en el tiempo que se requiere
> la respuesta**. No es solo "espera infinita": en tiempo real basta con no responder a tiempo.

## Deadlock en código Java (Cookbook, "Avoiding deadlocks")
El hilo A tiene el lock X y pide el Y; el hilo B tiene el Y y pide el X. Los dos esperan para siempre.
**El problema es que toman los locks en orden opuesto.** Solución práctica: **tomar siempre los locks en el mismo
orden**, no llamar código bloqueante con un lock tomado y **liberar en `finally`** (si no se hace `unlock()`, los
otros hilos esperan para siempre).

```java
// MAL: A hace lockX → lockY y B hace lockY → lockX
// BIEN: los dos hacen lockX → lockY (orden global)
lockX.lock();
try {
    lockY.lock();
    try { /* sección crítica */ } finally { lockY.unlock(); }
} finally { lockX.unlock(); }
```

## Deadlock en una RdP
![[img/rdp_deadlock.jpg]]

- **Deadlock (estado sumidero)**: un marcado en el que **no se puede disparar ninguna transición**.
- Una RdP está **libre de deadlock** para m₀ si **ningún** marcado alcanzable es un deadlock.
- En el **grafo de marcado** se ve como un nodo **sin arcos de salida** → [[23 Análisis - grafo de marcado, cobertura, invariantes, sifones]].
- **Viva ⇒ libre de deadlock** (no al revés). **Quasi-viva y libre de deadlock son independientes** (la figura: las
  dos redes son quasi-vivas, una tiene deadlock y la otra no).
- ⚠️ **Libre de deadlock para m₀ NO implica libre de deadlock para m > m₀**: con más tokens puede habilitarse una
  transición que antes nunca se sensibilizaba y que lleva a un deadlock. (Pregunta del 2.º parcial 2026 y del
  recuperatorio 2021.) → [[22 Propiedades de las RdP]]
- **Sifones**: si un sifón se vacía, sus transiciones de salida no vuelven a sensibilizarse nunca. Es la causa
  estructural de muchos deadlocks.

## Filósofos comensales (Dijkstra)
![[img/rdp_filosofos_enunciado.jpg]]

Dijkstra identificó el problema del dead-lock, propuso el **algoritmo del banquero** e ilustró el punto muerto con
los **filósofos comensales** (filmina de historia). Cinco filósofos, cinco tenedores; cada uno necesita los dos de
al lado. Si todos toman el izquierdo a la vez → deadlock. Soluciones típicas: un filósofo asimétrico (toma primero el
derecho) o tomar los dos tenedores de forma atómica (con un monitor). Modelado con RdP → [[24 Modelado clásico con RdP]].

## En el monitor con RdP (TP)
Si la red está libre de deadlock y el monitor **solo dispara transiciones sensibilizadas**, el programa no se
interbloquea por la lógica. Igual hay que cuidar la implementación: no dormir con el mutex tomado y siempre despertar
a quien corresponde (o liberar el mutex). → [[30 Monitor de concurrencia basado en RdP]]

> [!info] Fuera de lo visto en 2026
> Condiciones de Coffman, estrategias de prevención/evitación/detección y el detalle del algoritmo del banquero
> **no se dieron** (el banquero solo aparece nombrado en la historia de Dijkstra). Ningún parcial los preguntó.

## 🎤 Preguntas de coloquio
- Defina deadlock, starvation y livelock con las palabras de la cátedra.
- ¿Qué es starvation en un sistema de tiempo real?
- ¿Cómo se produce un deadlock con dos locks? ¿Cómo se evita?
- ¿Cómo se ve un deadlock en una RdP? ¿Y en el grafo de marcado?
- Si una RdP está libre de deadlock para m₀, ¿lo está para m > m₀? ¿Por qué?
