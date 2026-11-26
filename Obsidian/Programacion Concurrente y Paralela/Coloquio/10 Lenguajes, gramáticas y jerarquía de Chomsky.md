---
tags: [pcyp, coloquio, lenguajes]
---
# Lenguajes, gramáticas y jerarquía de Chomsky
↩ [[00 Índice Coloquio PCyP]]

## ¿Por qué en Concurrente?
Los [[13 Sistemas reactivos y dirigidos por eventos|sistemas reactivos]] se modelan como **autómatas** que reaccionan
a **secuencias de eventos**. El comportamiento de un sistema (y de una RdP) es un **lenguaje**: el conjunto de
secuencias de disparo posibles. Las **expresiones regulares** permiten verificar trazas (logs), como los invariantes de
transición del TP. Base bibliográfica: Cueva et al., *Lenguajes, Gramáticas y Autómatas en Procesadores de Lenguaje*.

## Definiciones previas
- **Alfabeto** Σ: conjunto finito y no vacío de símbolos.
- **Cadena** o palabra: secuencia finita de símbolos de Σ. Λ (o ε) es la **cadena vacía**; |x| es la longitud.
- **Concatenación**, **potencia** xⁿ, **prefijo**, **sufijo**, **subcadena**, **inversa**.
- **Σ\*** (clausura de Kleene) es el conjunto de todas las cadenas, incluida Λ. **Σ⁺ = Σ\* − {Λ}**.
- **Lenguaje**: cualquier subconjunto L ⊆ Σ\*. Operaciones: unión, concatenación, clausura, complemento, intersección.

## Gramática formal (Chomsky)
**G = (Σ_T, Σ_N, S, P)**:
- Σ_T son los **terminales**;
- Σ_N son los **no terminales**, o variables;
- S ∈ Σ_N es el **axioma**, o símbolo inicial;
- P son las **producciones** α → β.

Una cadena pertenece a **L(G)** si se **deriva** desde S aplicando producciones y queda formada solo por terminales.

## Jerarquía de Chomsky (gramática ↔ lenguaje ↔ autómata)
![[img/jerarquia_gramaticas.jpg]]
![[img/correspondencia_gramaticas_lenguajes.jpg]]

| Tipo | Gramática | Forma de las producciones | Lenguaje | Autómata reconocedor |
|---|---|---|---|---|
| **0** | Sin restricciones | α → β | Recursivamente enumerable | **Máquina de Turing** |
| **1** | Sensible al contexto | αAβ → αγβ, con \|γ\| ≥ 1 (no decreciente) | Sensible al contexto | **Autómata linealmente acotado** |
| **2** | Libre de contexto | A → γ | Libre de contexto | **Autómata de pila** |
| **3** | **Regular** | A → aB \| a (lineal por la derecha) | **Regular** | **Autómata finito** |

Cada clase **contiene** a la siguiente: 3 ⊂ 2 ⊂ 1 ⊂ 0.
- Ejemplo regular: identificadores, números, `(ab)*`.
- Ejemplo libre de contexto que **no** es regular: aⁿbⁿ, paréntesis balanceados (hace falta *contar*, y para eso una pila).
- Ejemplo sensible al contexto: aⁿbⁿcⁿ.

## Equivalencias importantes
- Gramática regular ⇔ autómata finito ⇔ **expresión regular** (Kleene) → [[12 Expresiones regulares]].
- Hay algoritmos para obtener la gramática regular de un AF y viceversa: cada estado es un no terminal y cada
  transición q —a→ p es una producción Q → aP.
- Los lenguajes de una RdP **acotada** son **regulares**, porque su grafo de marcado es un autómata finito. Una RdP no
  acotada puede generar lenguajes no regulares, como aⁿbⁿ.

## 🎤 Preguntas de coloquio
- Defina gramática formal y lenguaje generado.
- Explique la jerarquía de Chomsky y qué autómata reconoce cada tipo.
- ¿Por qué aⁿbⁿ no es regular? ¿Qué autómata lo reconoce?
- ¿Qué relación hay entre los lenguajes y las secuencias de disparo de una RdP?
