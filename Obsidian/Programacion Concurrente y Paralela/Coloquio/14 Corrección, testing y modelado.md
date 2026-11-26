---
tags: [pcyp, coloquio, modulo1]
creado: 2026-11-26
fuente: "Teórico 'Introducción a la Programación Concurrente 2013-17-18-20' (clase 3-7 ago)"
---
# Corrección del software, testing y modelado
↩ [[00 Índice Coloquio PCyP]] · ver también [[03 Problemas de la concurrencia - carrera, sección crítica, atomicidad]]

> [!important] Salió en parciales
> "Enumere dos limitaciones de la verificación automática" (1.º 2026 y 2021), "¿es factible un testing que verifique
> un programa concurrente?" (2020, recup. 2021), "los nodos y aristas del sistema de transición de estados" (2020),
> "por qué los modelos se centran en datos, recursos, interacción y concurrencia" (2020).

## Sistemas críticos
Sistemas cuyas fallas pueden causar **pérdida de vidas, catástrofes ecológicas o grandes pérdidas económicas**:
equipamiento médico, control de vehículos, control de procesos. Ejemplos de fallas de la filmina: Ariane 5 (1996,
conversión de float de 64 bits a entero de 16 → overflow), Therac-25 (radioterapia, sobredosis), Mars Climate Orbiter
(sistema imperial vs. métrico), misil Patriot (error de redondeo), Pentium FDIV, Airbus A320.

Las técnicas de la materia apuntan a sistemas críticos **reactivos, concurrentes y/o de tiempo real**.

## Limitaciones del testing y de la verificación
- Testing y simulación prueban algunas entradas y miran el comportamiento. **"El testing puede confirmar la presencia
  de errores, pero nunca garantizar su ausencia."**
- **Verificación automática**: tiene serias limitaciones. Por ejemplo, **decidir si un programa termina no es
  computable** (problema de la parada). Si se restringen las propiedades a verificar, algunas sí se pueden verificar
  automáticamente (por ejemplo, *model checking*).
- Comentario del profe en tu parcial: la frase del testing "corresponde al **testing**", no a la verificación
  automática. Otras limitaciones que anotó la cátedra: la verificación se basa en el **modelo**, y el modelo tiene
  que ser correcto.

> [!example] Respuesta de 2 limitaciones (verificación automática)
> 1. Hay propiedades **no computables**, como saber si un programa termina.
> 2. Verifica el **modelo**, no el código: si el modelo está mal o no coincide con la implementación, el resultado
>    no sirve.

## ¿Se puede testear un programa concurrente? → **No** (con confianza)
- Es muy difícil razonar sobre programas concurrentes, y por eso es muy difícil garantizar que son correctos.
- **Distintos interleavings** de las acciones atómicas pueden dar **distintos resultados**.
- La cantidad de interleavings es enorme: **el espacio de estados crece exponencialmente** con la cantidad de
  componentes y variables. Un test difícilmente encuentre el caso que falla (en el ejemplo de la filmina,
  "prácticamente imposible" llegar al overflow).

## Semántica: sistemas de transición de estados
![[img/transicion_estados_ejecuciones.jpg]]
*La filmina del ejemplo: cuál secuencia es una ejecución válida y cuáles no.*

Un programa concurrente se describe con un **sistema de transición de estados** (S, s₀, →), que es un **grafo
dirigido**:
- **Nodos** = **estados** del sistema (combinación de valores de todas las variables, incluidos los *program
  counters* de cada proceso). Pueden ser infinitos.
- **Aristas** = **transiciones atómicas** entre estados, dadas por las sentencias del programa.
- Un nodo distinguido es el **estado inicial**.

**Ejemplo de la filmina**: S = {0,1} × {0,1}, s₀ = (0,0), y las transiciones (x,y)→(x,0), (x,y)→(x,1), (x,y)→(y,y).
Una ejecución válida es una secuencia de estados en la que **cada paso** es una de esas transiciones y que **empieza
en (0,0)**. Por eso `(0,1)(0,0)...` no es una ejecución: no arranca en s₀. Y `...(0,1)(1,0)...` tampoco: ninguna regla
lleva de (0,1) a (1,0) (la tercera regla daría (1,1)).

Quien hace los cambios de estado en Java es la **JVM** (comentario del profe).

## El enfoque de modelar
- **Abstracción**: aislar conceptualmente una propiedad y pensar qué es, ignorando las demás.
- Un **modelo** es una representación abstracta que permite concentrarse en lo que se quiere analizar. Las álgebras de
  procesos (**Redes de Petri**, CSP, CCS, LOTOS) construyen estos modelos.
- Los modelos de la materia se centran en **representación de datos, asignación de recursos, interacción con el
  usuario/entorno y concurrencia**, porque eso es lo que determina el comportamiento real del programa concurrente.
- Con el modelo se verifican **propiedades de seguridad** (no pasa nada malo: exclusión mutua, invariantes) y de
  **progreso/vivacidad** (algo bueno termina pasando), de forma **exhaustiva** para todas las secuencias de eventos.
- **Máquinas de estados**: intuitivas y con base matemática, pero su representación gráfica **limita la
  complejidad**. Por eso usamos **Redes de Petri**.

## 🎤 Preguntas de coloquio
- ¿Qué es un sistema crítico? Dé un ejemplo de falla.
- Dos limitaciones de la verificación automática. ¿Y del testing?
- ¿Por qué no alcanza el testing para un programa concurrente?
- En el sistema de transición de estados, ¿qué representan los nodos y qué las aristas?
- ¿Por qué usamos RdP y no máquinas de estado?
