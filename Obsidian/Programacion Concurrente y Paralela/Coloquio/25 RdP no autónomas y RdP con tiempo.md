---
tags: [pcyp, coloquio, modulo6, rdp]
actualizado: 2026-11-26
fuente: "RdP Clase 1 (autónoma vs no autónoma), 'Filminas Redes de Petri Temporales' (García Izquierdo) y paper CACIC de la ecuación de estado generalizada"
---
# RdP no autónomas y RdP con tiempo
↩ [[00 Índice Coloquio PCyP]]

## Autónoma vs. no autónoma (RdP Clase 1)
- **Autónoma**: evoluciona **solo** por la regla de sensibilidad; los instantes de disparo son desconocidos o no se
  indican. Ejemplo: el ciclo de las estaciones (sabemos que después de primavera viene verano, pero no cuándo).
- **No autónoma**: además de estar sensibilizada, la transición depende de **eventos externos** y/o del **tiempo**.
  - Motor que arranca y para: T1 dispara **cuando llega la orden de arranque** (evento externo) → RdP **sincronizada**.
  - Semáforo de tránsito: T1 dispara **60 s** después de sensibilizarse → RdP **con tiempo**.

> [!important] Pregunta del 2.º parcial 2026 y 2020
> "¿Qué tipo de red evoluciona por los disparos de sus transiciones que cumplen la condición de sensibilidad?" →
> **autónoma**. "¿... sensibilizadas y asociadas a un evento externo?" → **no autónoma (sincronizada)**.

**Para qué sirven las interpretaciones**: el formalismo de una RdP autónoma no dice qué significan sus elementos. La
**interpretación** conecta la red con la realidad (eventos, tiempo, predicados sobre datos, prioridades) y **reduce el
indeterminismo**. Las RdP autónomas ya son *semi-interpretadas*: plazas = variables de estado, transiciones =
transformadores del estado.

## RdP con Tiempo (RdPT)
**N = {P, T, Pre, Post, M₀, CIS}**, donde **CIS** asigna a cada transición un **intervalo estático [αᵢ, βᵢ]**
(racionales ≥ 0; β puede ser ∞; α ≤ β).
- **α = EFT** (*earliest firing time*), instante de disparo más cercano.
- **β = LFT** (*latest firing time*), instante de disparo más lejano.
- [α, α]: tiempo fijo. [0, ∞]: sin restricción temporal = autónoma (no se dibuja). [0, 0]: inmediata.
- **Semántica de tiempo de sensibilización**: se cuenta el tiempo **desde que la transición quedó sensibilizada**; el
  disparo sigue siendo atómico. Es la que usamos.
- **Estado** = **(M, I)**: el marcado M y el vector I de intervalos de disparo de todas las transiciones
  sensibilizadas. El tiempo es parte del estado, así que el grafo de alcanzabilidad explota; se analiza con
  **discretización** o con el **grafo de clases de estados** (*State Class Graph*).

### Tipos de transiciones (para tiempo real)
| Tipo | Intervalo | Modela |
|---|---|---|
| **CODE** | [α, β] = tiempo mínimo y máximo de ejecución | Ejecución de código o una actividad. Parte operativa; su prioridad sale de la planificación |
| **TIME** | [α, α] | Actividad temporal: **timeout**, **activación periódica** |
| **SYCO** | [0, 0] (inmediata) | Sincronización y el resto; sin significado temporal |

**Política de resolución de conflictos** (filmina "La implementación"):
1. Primero las **SYCO** (son instantáneas); si hay varias, por **prioridad**.
2. Después **CODE** y **TIME**: dispara antes **la que termina antes** (menor tiempo de sensibilización); si empatan,
   **TIME es más prioritaria**.

**Simplificaciones de la implementación**: semántica de servidor único, disparo inmediato de SYCO, comienzo inmediato
del código de las CODE, semántica de tiempo de sensibilización.

### Situaciones que se modelan
- Ejecución de código secuencial (una CODE con sus plazas de entrada).
- Activación **periódica** y **aperiódica**.
- **Timeout en ejecución** (se abandona si no termina antes de un instante), **timeout en comunicación** (para no
  esperar infinito) y **transferencia asíncrona de control** (abandonar ante un evento).

> [!warning] Las tres últimas **solo** se pueden modelar con **tiempo de sensibilización**
> Con semántica de tiempo de **disparo** (duración) las transiciones no son interrumpibles. Por eso la cátedra
> eligió tiempo de sensibilización.

Detalle útil: **el peor caso de cada parte no es el peor caso del sistema completo** (con intervalos, una actividad
más larga puede hacer que salte un timeout y cambie el camino).

### Restricciones del modelo (las que pide la cátedra)
Pesos de arcos unitarios o enteros; con o sin arco inhibidor; plazas limitadas; **toda transición disparable al menos
una vez** (quasi-viva); grado de sensibilización (1 = secuencial sin código reentrante, 2 = paralelo con código
reentrante); cada plaza con **una sola CODE de salida** (no ejecuta dos códigos a la vez).

### Eventos de activación
De **entorno** (externos, como interrupciones), **internos** (cambio de estado del sistema) y **temporales** (paso del
tiempo). Patrones: periódico, irregular, acotado (separación mínima), en ráfaga, no acotado.

## Caso de estudio: bomba de agua de una mina
Sistema clásico de tiempo real: bombear agua del sumidero, pero **la bomba no debe funcionar si el metano supera el
umbral** (explosión).
- Sensores: CH₄ y CO (lectura periódica, conversión de 40 ms, plazo 60 ms con período 100 ms), flujo de aire, flujo de
  agua, detectores de nivel (por eventos, respuesta en 200 ms).
- Plazos: apagar la bomba e informar al operador en **1 s** ante metano alto.
- Requisito de parada: **R·T + D < M** (R = tasa de acumulación de metano, T = período de muestreo, D = plazo de
  parada, M = margen de seguridad); con desplazamiento de período, **R·2T + D < M**.
- La lectura del dispositivo se protege con un **timeout**: si no responde, se suspende y se avisa al operador.

## Otras interpretaciones (solo nombradas)
**TER nets** (los tokens llevan un *timestamp* llamado **chronos**), **TB nets** (caso particular de TER), RdP
**coloreadas** (tokens con color; desplegar una coloreada da una RdP ordinaria). Estocásticas e interpretadas aparecen
solo mencionadas.

## Ecuación de estado generalizada (paper CACIC de la cátedra)
Extiende **mᵢ₊₁ = mᵢ + W·σ** para RdP **no autónomas y temporales**, con **arcos inhibidores, lectores y reset**,
eventos y guardas. Cada extensión se agrega como un **vector binario** que se combina (AND) con el de sensibilizadas:
- **Inhibidor**: si hay token en la plaza, la transición **no** está sensibilizada.
- **Lector**: si **no** hay token, no está sensibilizada; al disparar **no consume** el token.
- **Reset**: al disparar, **vacía** la plaza.
- **Evento**: la transición necesita que su cola tenga al menos un evento.
- **Temporal**: el tiempo transcurrido desde la última sensibilización debe estar dentro de [α, β].

Inhibidores y lectores **permiten modelar prioridades**. Esta ecuación es la base del algoritmo del monitor del TP →
[[30 Monitor de concurrencia basado en RdP]].

> [!example] Pregunta del 2.º parcial 2026
> "Cuando una transición se dispara, ¿qué pasa con los tokens de las plazas con **arcos inhibidores** que llegan a
> ella?" → **No se modifican**: el inhibidor solo condiciona la sensibilización.

## Implementación de una transición temporal en el monitor
1. Al sensibilizarse, guardar el **timestamp**.
2. Si un hilo quiere dispararla antes de `t_sens + α`, **libera el mutex, duerme lo que falta** y vuelve a competir.
3. Al dispararse o desensibilizarse, se **reinicia** el reloj.

![[img/seq_monitor_con_tiempo.jpg]]
*Diagrama de secuencia del monitor con tiempo (material del aula, clase del 5 al 9 de octubre).*

## 🎤 Preguntas de coloquio
- ¿Qué es una RdP no autónoma? Dé un ejemplo sincronizado y uno temporal.
- Defina RdPT. ¿Qué son EFT y LFT? ¿Por qué el estado no es solo el marcado?
- Tipos de transición CODE, TIME y SYCO. ¿Cómo se resuelven los conflictos entre ellas?
- ¿Por qué elegimos semántica de tiempo de sensibilización?
- ¿Qué agrega la ecuación de estado generalizada? Explique inhibidor, lector y reset.
