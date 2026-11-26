---
tags: [pcyp, coloquio, modulo4, rdp]
---
# Análisis: grafo de marcado, cobertura, invariantes, sifones
↩ [[00 Índice Coloquio PCyP]]

Hay dos grandes familias de métodos: **enumeración** (grafo de marcado y árbol de cobertura) y **álgebra lineal**
(ecuación fundamental e invariantes). Además: **reducción** y **sifones/trampas**.

## 1. Grafo de marcado (grafo de alcanzabilidad)
![[img/rdp_grafo_de_marcado.jpg]]

Los nodos son los **marcados alcanzables** y los arcos, los **disparos** M —t→ M'.
- Si la red es **acotada**, el grafo es **finito** y es un **autómata finito**: permite decidir **todas** las propiedades.
  - Acotada o segura: máximo de cada componente.
  - Deadlock: nodos sin arcos de salida.
  - Viva: desde cada nodo se alcanza un arco de cada transición.
  - Reversible: M₀ es alcanzable desde todos los nodos (componente fuertemente conexa).
- Problema: la **explosión de estados**.
- Ejemplo: la red del TP Final tiene 52 marcados, 0 deadlocks y es reversible → [[33 TP Final - Guía de estudio (mi código)]].

## 2. Árbol de cobertura (*coverability root tree*)
![[img/rdp_arbol_cobertura.jpg]]

Sirve para redes **no acotadas**. Se construye como el de alcanzabilidad, pero si aparece un marcado Mᵢ > Mⱼ (con Mⱼ un
ancestro), las componentes que crecieron se reemplazan por **ω** (infinito).
- **Siempre es finito.**
- Permite decidir **acotamiento** (no aparece ω) y **quasi-vivacidad**.
- **No** decide vivacidad ni alcanzabilidad exacta, porque se pierde información.
- Si la red es acotada, coincide con el árbol de alcanzabilidad.

## 3. Álgebra lineal
### Ecuación fundamental
M = M₀ + I·σ̄ → [[20 Redes de Petri - definición, disparo, ecuación de estado]]

### P-invariantes (invariantes de plaza / marcado, P-semiflujos)
![[img/rdp_componentes_conservativos.jpg]]
*Ejemplo de las 4 estaciones: m1+m2+m3+m4 = 1 → "en todo momento estamos en una y solo una estación" (pregunta del 2.º parcial 2020).*

Vectores **y ≥ 0** (y ≠ 0) tales que **yᵀ · I = 0**. Entonces, **para todo marcado alcanzable**:
$$y^T M = y^T M_0 = \text{constante}$$
- El **soporte** de y (las plazas con yᵢ > 0) es un **componente conservativo**.
- La **estructura** (ser conservativo) no depende de M₀; la **constante** sí.
- Significado típico: "el sistema está en uno y solo un estado", "se conserva la cantidad de recursos o de procesos",
  "plazas complementarias" (P₂ + P'₂ = capacidad).
- Si todas las plazas están cubiertas, la red es **conservativa** y **estructuralmente acotada**.
- En el TP Final: `P0+…+P6+P9 = 3`, `P2+P3+P4+P7 = 1`, `P4+P5+P6+P8 = 1`.

### T-invariantes (invariantes de transición / disparo, T-semiflujos)
Vectores **x ≥ 0** tales que **I · x = 0**. Si se dispara cada transición xᵢ veces, **se vuelve al mismo marcado**.
- El **soporte** es un **componente repetitivo**: modela **ciclos de trabajo** (un ciclo completo de un proceso).
- La existencia de x > 0 no garantiza que la secuencia sea **disparable**: depende del marcado.
- Si hay un T-invariante que cubre todas las transiciones, la red es **consistente**.
- En el TP Final hay 3 T-invariantes, uno por flujo: tarjeta, alto riesgo y transferencia.

### Uso en la implementación
- Los **P-invariantes** se verifican **después de cada disparo**: es un chequeo de corrección en tiempo de ejecución.
- Los **T-invariantes** se verifican **sobre el log** con regex al final → [[12 Expresiones regulares]].

## 4. Sifones y trampas
![[img/rdp_sifon.jpg]]
![[img/rdp_trampa.jpg]]
*Sifón: solo puede **perder** tokens; si se vacía, sus transiciones mueren. Trampa: solo puede **ganar** tokens; una vez marcada, queda marcada.*

- **Sifón** (*siphon*) S: •S ⊆ S•. Toda transición que **pone** tokens en S también **saca** de S. **Si un sifón se
  vacía, queda vacío para siempre**: las transiciones que dependen de él mueren.
- **Trampa** (*trap*) Q: Q• ⊆ •Q. Toda transición que saca de Q también pone en Q. **Si una trampa tiene tokens, nunca
  se vacía.**
- Relación con la vivacidad (**Commoner**, para redes de libre elección): la red es viva si y solo si **todo sifón
  contiene una trampa marcada**. Un sifón que puede vaciarse es una fuente típica de **deadlock**.

## 5. Métodos de reducción
Se aplican reglas que **preservan** propiedades (acotamiento, vivacidad): fusión de plazas en serie, fusión de
transiciones en serie, eliminación de plazas implícitas y de auto-bucles. Se analiza la red reducida, que es más
chica. Sirve para gestionar el **tamaño y la complejidad** de los modelos (programa, punto 5).

## 6. Software
**PIPE** (Platform Independent Petri net Editor), usado en la materia: *State Space Analysis* (acotada, segura,
deadlock), *Invariant Analysis* (P y T), matriz de incidencia, simulación, grafo de alcanzabilidad. También Petrinator
(Java) y Snoopy (en el aula).

## 🎤 Preguntas de coloquio
- ¿Qué es el grafo de marcado? ¿Qué propiedades permite determinar y cuándo?
- ¿Para qué sirve el árbol de cobertura? ¿Qué significa ω? ¿Qué no puede decidir?
- Defina P-invariante y T-invariante. Interprételos en un ejemplo.
- ¿Qué es un componente conservativo? ¿Y uno repetitivo?
- ¿Qué es un sifón? ¿Qué relación tiene con el deadlock?
