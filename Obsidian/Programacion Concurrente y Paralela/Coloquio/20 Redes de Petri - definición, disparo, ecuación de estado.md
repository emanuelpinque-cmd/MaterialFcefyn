---
tags: [pcyp, coloquio, modulo3, rdp]
---
# Redes de Petri: definición, disparo, ecuación de estado
↩ [[00 Índice Coloquio PCyP]]

## Definición
Una **RdP marcada** es **R = (P, T, Pre, Post, M₀)**:
- **P = {P₁…Pₙ}**: conjunto finito, no vacío, de **plazas** (lugares). Modelan **estados, condiciones o recursos**.
- **T = {T₁…Tₘ}**: conjunto finito, no vacío, de **transiciones**. Modelan **eventos o acciones**. P ∩ T = ∅.
- **Pre: P × T → ℕ**: pesos de los arcos **plaza → transición** (entrada).
- **Post: P × T → ℕ**: pesos de los arcos **transición → plaza** (salida).
- **M₀: P → ℕ**: **marcado inicial** (tokens en cada plaza).

> [!important] Grafo bipartito (pregunta del 1.er parcial)
> Hay dos tipos de nodos (plazas y transiciones), y los arcos **solo unen nodos de distinto tipo**: plaza→transición o
> transición→plaza. **Nunca** plaza→plaza ni transición→transición. Entre dos nodos hay como máximo un arco, y se
> pondera con un peso.

Vocabulario:
- **•t** son las plazas de entrada de t (*upstream*) y **t•** sus plazas de salida (*downstream*).
- Una **transición fuente** no tiene plazas de entrada; una **transición sumidero** no tiene plazas de salida.
- El **marcado** define el **estado** del sistema. La evolución del estado es la evolución del marcado.

## Sensibilización y disparo
![[img/rdp_disparo.jpg]]

- **t está sensibilizada** (habilitada) en M si **M(p) ≥ Pre(p, t) para toda p**.
- **Disparar t**: **M' = M − Pre(·,t) + Post(·,t)**. Se notan M —t→ M' y M[t⟩M'.
- Que una transición esté sensibilizada **no obliga a dispararla**: solo es una posibilidad (RdP autónoma). Si hay
  varias sensibilizadas, la próxima evolución será el disparo de alguna de ellas.
- El disparo es **indivisible** (atómico, duración cero) en la RdP autónoma.
- **Grado de sensibilización** E(t): cuántas veces puede dispararse t con el marcado actual.

## Matriz de incidencia y ecuación de estado (ecuación fundamental)
**I = Post − Pre** (n × m). Cada columna es el efecto de disparar esa transición.

Con una secuencia de disparo σ, el **vector de disparos** (vector característico) **σ̄** cuenta cuántas veces se dispara
cada transición:
$$M_k = M_0 + I \cdot \bar\sigma$$

- Es una condición **necesaria pero no suficiente** de alcanzabilidad: puede haber soluciones σ̄ ≥ 0 que no
  corresponden a ninguna secuencia de disparo realizable (soluciones espurias).
- **Ecuación de estado generalizada** (paper de la cátedra, Micolini et al., CACIC): extiende la ecuación para incluir
  arcos inhibidores, lectores y de reset, y transiciones temporales. Usa vectores de sensibilización que el monitor
  calcula en cada disparo → [[30 Monitor de concurrencia basado en RdP]].

> [!tip] Plaza en un auto-bucle (arco de lectura)
> Si una plaza es entrada y salida de la misma transición, I no ve ese arco (se anula: 1 − 1 = 0). Por eso hacen falta
> Pre y Post por separado, o una matriz de arcos lectores, para decidir la sensibilización.

## RdP autónoma vs. no autónoma
![[img/rdp_pura.jpg]]
*RdP pura = sin auto-lazos. Toda red impura se puede convertir en pura.*

- **Autónoma**: evoluciona **solo por la regla de sensibilización** y no se sabe cuándo dispara (descripción
  cualitativa: el ciclo de las estaciones).
- **No autónoma**: el disparo depende también de **eventos externos** (RdP sincronizada, como la orden de arranque de
  un motor) o del **tiempo** (RdP temporal, como un semáforo de tránsito que cambia a los 60 s).
  → [[25 RdP no autónomas y RdP con tiempo]]

> [!important] Pregunta del 2.º parcial
> Una red que evoluciona por el disparo de transiciones que cumplen la condición de sensibilidad es una **RdP autónoma**.

## Ventajas como modelo de sistemas concurrentes
Representan naturalmente **concurrencia, sincronización, exclusión mutua, conflicto (elección), recursos y
causalidad**. Tienen una **base matemática** (álgebra lineal, grafos) para verificar propiedades **antes de
implementar**: [[22 Propiedades de las RdP]], [[23 Análisis - grafo de marcado, cobertura, invariantes, sifones]].

## 🎤 Preguntas de coloquio
- Defina RdP. ¿Por qué es un grafo bipartito?
- ¿Cuándo está sensibilizada una transición? ¿Cómo cambia el marcado al dispararla?
- Escriba la ecuación de estado. ¿Alcanza para decidir si un marcado es alcanzable?
- ¿Qué es el grado de sensibilización?
- RdP autónoma vs. no autónoma: dé ejemplos.
