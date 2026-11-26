---
tags: [pcyp, coloquio, modulo4, rdp]
---
# Propiedades de las RdP
↩ [[00 Índice Coloquio PCyP]]

> [!info] Propiedades de comportamiento vs. estructurales
> Las de **comportamiento** dependen de **M₀**: acotamiento, vivacidad, deadlock, reversibilidad.
> Las **estructurales** valen para **todo** M₀: estructuralmente acotada, conservativa, repetitiva, invariantes.

## Alcanzabilidad
**R(M₀)**: el conjunto de marcados alcanzables desde M₀ por alguna secuencia de disparo finita.

## Acotamiento y seguridad
![[img/rdp_limitada.jpg]]

- **Plaza k-acotada**: M(p) ≤ k para todo M ∈ R(M₀). **Red k-acotada**: todas sus plazas lo son.
- **Segura** (*safe*): 1-acotada, es decir, 0 o 1 token en cada plaza, en todo marcado alcanzable.
- **Estructuralmente acotada**: acotada para **cualquier** M₀ finito.
- Si una red tiene una plaza no acotada, el espacio de estados es infinito.
- **En software**: acotada significa memoria finita. **Una RdP segura modela recursos exclusivos.**

> [!important] Pregunta del 2.º parcial
> **RdP segura y hilos, con un hilo por plaza**: como cada plaza tiene a lo sumo 1 token, **no puede haber dos hilos a
> la vez en el mismo estado o sección**. La red garantiza la **exclusión mutua** de cada actividad sin locks extra, y
> se evitan las condiciones de carrera sobre los datos asociados a esa plaza.

## Vivacidad
| Nivel | Definición |
|---|---|
| **Transición muerta** (L0) | Nunca puede dispararse |
| **Quasi-viva** (L1) | Puede dispararse **al menos una vez** desde M₀: ∃ M ∈ R(M₀) con t sensibilizada. Indica un diseño "sintácticamente correcto": cada evento ocurre alguna vez |
| **Viva** (L4) | Desde **todo** marcado alcanzable existe una secuencia que la dispara. Siempre se puede volver a disparar |
| **Red viva** | Todas sus transiciones son vivas |
| **Red seudo-viva** | En todo marcado alcanzable **alguna** transición está sensibilizada, es decir, **libre de deadlock** |

> [!important] Pregunta del 2.º parcial
> Una transición **quasi-viva** se puede disparar **al menos una vez**. No hay garantía de que se pueda volver a disparar.

## Deadlock (bloqueo, estado sumidero)
![[img/rdp_deadlock.jpg]]
*Las dos redes son quasi-vivas: la de la izquierda tiene deadlock y la de la derecha no → quasi-viva y libre de deadlock son independientes.*

Es un marcado alcanzable **sin ninguna transición sensibilizada**. La red es **libre de deadlock** si no tiene ninguno.

### Relaciones
- **Viva ⇒ libre de deadlock.** La inversa **no** vale: puede haber transiciones que mueren sin que la red se bloquee.
- **Quasi-vivacidad y ausencia de deadlock son independientes.**
- Vivacidad y deadlock **dependen del marcado inicial**.

> [!important] Pregunta del 2.º parcial
> **¿Se mantienen la vivacidad y la ausencia de interbloqueo al aumentar el marcado?** **No.** Agregar tokens puede
> habilitar secuencias que lleven a un deadlock, o matar transiciones. La quasi-vivacidad, en cambio, **sí** se mantiene
> al aumentar el marcado.

## Reversibilidad y home state
- **Home state** Mₕ: es alcanzable **desde todo** marcado alcanzable.
- **Reversible** (reinicializable): **M₀ es un home state**.
- Una red viva con un home state es **consistente**. En el TP Final se probó reversibilidad por exhaustión ⇒ viva.

## Conflicto, concurrencia, persistencia
- **Conflicto estructural**: ≥ 2 transiciones con **una plaza de entrada en común**. Es una propiedad **de la estructura**,
  independiente del marcado.
- **Conflicto efectivo**: hay un conflicto estructural **y** un marcado M que sensibiliza a esas transiciones, pero la
  plaza **no tiene tokens suficientes para disparar todas**. Depende del marcado.
- **Conflicto general**: tiene en cuenta los **grados de sensibilización**. Los tokens no alcanzan para disparar todas
  según sus grados, aunque se pueda disparar cualquiera de a una.
- **Transiciones concurrentes**: están sensibilizadas y son **causalmente independientes**, así que pueden dispararse en
  cualquier orden o **simultáneamente** (disparo múltiple [T₁T₂]). En general no comparten plazas de entrada, o la
  plaza compartida tiene tokens suficientes.
- **Persistente**: para todo par de transiciones sensibilizadas, disparar una **no deshabilita** a la otra. Una
  transición solo se deshabilita disparándose. Sin conflicto efectivo ⇒ persistente. Sin conflicto estructural ⇒
  estructuralmente persistente.

> [!important] Preguntas del 2.º parcial
> - Las **transiciones concurrentes** son causalmente independientes y pueden dispararse al mismo tiempo. Las
>   **transiciones en conflicto** son tales que el disparo de una afecta a la otra: no pueden dispararse todas porque
>   no alcanzan los tokens (conflicto efectivo).
> - **Estructural vs. efectivo**: el estructural depende solo de la topología (una plaza con varias transiciones de
>   salida); el efectivo requiere además un marcado en el que los tokens no alcanzan para todas.

## Otras
- **Secuencia repetitiva**: σ con M₀ —σ→ M ≥ M₀. Si M = M₀ es **estacionaria**. **Completa** si contiene todas las transiciones.
- **Red consistente**: existe una secuencia repetitiva estacionaria completa (todas las transiciones con x > 0 en I·x = 0).
- **Red conservativa**: todas las plazas están cubiertas por P-invariantes positivos (la cantidad ponderada de tokens se conserva). Conservativa ⇒ estructuralmente acotada.
- **Terminación**: no hay secuencias infinitas de disparo. Un SO o un sistema reactivo, en cambio, **no** debe terminar.

## Cómo se determinan
Con el **grafo de marcado** (si la red es acotada, se pueden ver *todas*) y con el **álgebra lineal** (invariantes):
[[23 Análisis - grafo de marcado, cobertura, invariantes, sifones]].

> [!important] Pregunta del 2.º parcial
> **¿Con un grafo de marcado se determinan todas las propiedades?** **Sí, si la red es acotada**, porque el grafo es
> finito. **Segura**: se revisa que en **todos los nodos** (marcados) cada componente sea ≤ 1. Si la red no es acotada,
> se usa el **árbol de cobertura**, que pierde información (vivacidad y alcanzabilidad exacta no se pueden decidir).

## 🎤 Preguntas de coloquio
- Defina red acotada y segura. ¿Qué significa para el software?
- Niveles de vivacidad. ¿Viva ⇒ libre de deadlock? ¿Y la recíproca?
- ¿Las propiedades se mantienen al aumentar el marcado?
- Conflicto estructural vs. efectivo vs. general. Transiciones concurrentes vs. en conflicto.
- ¿Qué es una red reversible? ¿Para qué sirve?
- ¿Qué relación hay entre RdP segura y un hilo por plaza?
