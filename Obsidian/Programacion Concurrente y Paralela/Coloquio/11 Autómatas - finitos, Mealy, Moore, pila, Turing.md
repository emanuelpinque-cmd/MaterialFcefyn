---
tags: [pcyp, coloquio, lenguajes]
---
# Autómatas: finitos, Mealy, Moore, pila, Turing
↩ [[00 Índice Coloquio PCyP]]

## Autómata (modelo general, máquina secuencial)
**A = (E, S, Q, f, g)**:
- E son las entradas; S son las salidas; Q son los estados (finito o infinito);
- **f: E × Q → Q** es la función de transición (estado siguiente);
- **g: E × Q → S** es la función de salida.

- **Estado**: toda la información necesaria para deducir, dado el símbolo de entrada actual, cuál será la salida. Resume
  la **historia** de las entradas.
- **Configuración**: la situación del autómata en un instante dado. **Movimiento**: el paso entre dos configuraciones.
- Se puede representar con una **tabla de transiciones** (filas: estados; columnas: entradas) o con un **diagrama**
  (grafo dirigido: los nodos son estados y los arcos, eventos).

## Mealy vs Moore
![[img/mealy_moore.jpg]]

| | **Mealy** | **Moore** |
|---|---|---|
| Salida | depende del **estado actual y de la entrada**: g: Q × E → S | depende **solo del estado**: g: Q → S |
| En el diagrama | la salida va **en el arco**, junto al evento | la salida va **en el estado** |
| Cantidad de estados | en general menos | en general más |
| Respuesta | inmediata (combinacional respecto de la entrada) | un paso "retardada" |

> [!important] Pregunta del 1.er parcial
> En una máquina de **Mealy**, el símbolo de salida está relacionado **con la entrada y el estado actual**.

Toda máquina de Mealy tiene una de Moore equivalente, y viceversa. Si se admite la entrada vacía, solo se puede
extender g cuando a cada estado le corresponde **una única** salida, es decir, cuando la máquina es de Moore.

## Autómata finito (reconocedor)
**AF = (Σ, Q, q₀, δ, F)**, donde F son los estados de aceptación. Acepta x si, partiendo de q₀ y leyendo x, termina en F.
- **AFD**: δ: Q × Σ → Q, determinista.
- **AFN**: δ: Q × Σ → 𝒫(Q), puede tener transiciones con Λ.
- **AFD ≡ AFN**: por la construcción de subconjuntos, aunque los estados pueden crecer exponencialmente.
- **Minimización**: se agrupan los estados equivalentes.

Reconocen exactamente los **lenguajes regulares** (tipo 3).

## Autómata de pila (AP)
![[img/automata_pila.jpg]]
*Ejercicio de la filmina: autómata de pila para aⁿbⁿ en JFLAP.*

Es un AF con una **pila** de memoria infinita: δ: Q × (Σ ∪ {Λ}) × Γ → 𝒫(Q × Γ\*). Reconoce los lenguajes **libres de
contexto** (tipo 2), por ejemplo aⁿbⁿ: apila con cada `a` y desapila con cada `b`.

## Autómata linealmente acotado (ALA)
Es una MT cuya cinta está **limitada al largo de la entrada**. Reconoce los lenguajes **sensibles al contexto** (tipo 1).

## Máquina de Turing (MT)
![[img/maquina_turing.jpg]]
![[img/jerarquia_automatas.jpg]]

Tiene una cinta infinita con cabezal de lectura y escritura que se mueve a izquierda y derecha:
δ: Q × Γ → Q × Γ × {L, R}. Reconoce los lenguajes **recursivamente enumerables** (tipo 0) y es el modelo de
**computabilidad**. Ahí aparecen los **problemas indecidibles**, como el problema de la parada: por eso no se puede
verificar automáticamente cualquier programa ([[01 Concurrencia, paralelismo, procesos e hilos]]).

## Conexión con Concurrente
- Un **sistema reactivo** es una máquina de Mealy o de Moore que responde a eventos.
- El **grafo de marcado** de una RdP acotada **es un autómata finito**: los estados son los marcados y las
  transiciones, los disparos.
- El **monitor** actúa como un autómata: el estado es el marcado, la entrada es el pedido de disparo y la salida es
  disparar o bloquear.

## 🎤 Preguntas de coloquio
- Defina autómata. ¿Qué es el estado de un autómata?
- Diferencias entre Mealy y Moore. ¿Con qué se relaciona la salida en cada una?
- ¿Qué lenguaje reconoce cada autómata de la jerarquía?
- ¿Qué relación hay entre el grafo de marcado de una RdP y un autómata finito?
