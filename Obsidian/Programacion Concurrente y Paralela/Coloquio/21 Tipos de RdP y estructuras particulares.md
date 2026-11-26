---
tags: [pcyp, coloquio, modulo3, rdp]
---
# Tipos de RdP y estructuras particulares
↩ [[00 Índice Coloquio PCyP]]

## Clasificación (programa, módulo 3)
| Tipo | Característica |
|---|---|
| **Ordinaria** | Todos los arcos tienen peso 1 |
| **Generalizada** | Arcos con peso > 1. Toda generalizada puede transformarse en ordinaria equivalente |
| **Pura** | No tiene auto-bucles (ninguna plaza es a la vez entrada y salida de la misma transición). Pre y Post quedan determinados por I |
| **Simple** | Cada transición está en a lo sumo un conflicto, o dos transiciones no comparten exactamente las mismas condiciones (según el autor) |
| **Finita / acotada** | El número de marcados alcanzables es finito |
| **Con capacidad** | Las plazas tienen una capacidad máxima. Se pueden convertir a ordinarias con **plazas complementarias** |
| **Coloreada** (CPN) | Los tokens tienen "color" (datos). Una plaza o transición coloreada equivale a un **conjunto** de plazas o transiciones ordinarias (*plegado*). El **despliegue** completo da una RdP ordinaria. Más compacta, mismo poder |
| **Extendida** | Agrega **arcos inhibidores**, lectores (*test*) o de reset. Con inhibidores, el poder expresivo llega al de una **máquina de Turing** (se pueden testear ceros) |
| **Con prioridad** | Se asocia π(t) ∈ ℕ. Entre las sensibilizadas dispara la de mayor prioridad. Resuelve conflictos |
| **No autónoma** | Sincronizadas, temporizadas, temporales, estocásticas → [[25 RdP no autónomas y RdP con tiempo]] |

### Arcos especiales
![[img/rdp_capacidad_finita.jpg]]
![[img/rdp_prioridades.jpg]]

- **Inhibidor** (con un círculo en la punta): t está sensibilizada solo si la plaza tiene **menos** tokens que el peso
  (en general, **0 tokens**). **Al disparar no se quitan tokens** de esa plaza.
  > [!important] Pregunta del 2.º parcial
  > Cuando una transición se dispara, los tokens de las plazas con arcos inhibidores hacia ella **no se modifican**: el
  > arco inhibidor solo condiciona la sensibilización.
- **Lector (test)**: exige que haya tokens, pero **no los consume**.
- **Reset**: al disparar, **vacía** la plaza.

## Estructuras particulares
![[img/rdp_maquina_de_estado.jpg]]
![[img/rdp_libre_conflicto.jpg]]
![[img/rdp_libre_eleccion.jpg]]
![[img/rdp_relaciones_subclases.jpg]]

- **Grafo de estado** (máquina de estados): **cada transición tiene exactamente una entrada y una salida**. Con 1 token
  equivale a un autómata finito, porque el sistema está en un solo estado a la vez. **Puede tener conflictos, pero no
  sincronizaciones.**
- **Grafo de eventos** (grafo marcado): **cada plaza tiene exactamente una transición de entrada y una de salida**. Es
  el dual del grafo de estado. **No tiene conflictos**, pero sí sincronizaciones y concurrencia. El número de tokens de
  cada circuito elemental es invariante (es un P-semiflujo).
- **Libre de conflicto**: cada plaza tiene a lo sumo una transición de salida (o, si tiene varias, es un auto-bucle).
- **Libre elección** (*free choice*): si dos transiciones comparten una plaza de entrada, **esa es su única** plaza de
  entrada. El conflicto se resuelve "libremente", sin depender de otras plazas. Admite teoremas fuertes de vivacidad
  (Commoner).
- **Libre elección extendida**, **simple** (*asymmetric choice*).

## Patrones de modelado (bloques básicos)
| Patrón | Estructura |
|---|---|
| **Secuencia** | P → T → P → T |
| **Concurrencia (fork / paralelismo)** | Una transición con **varias** plazas de salida |
| **Sincronización (join / rendezvous)** | Una transición con **varias** plazas de entrada |
| **Conflicto (elección)** | Una plaza con **varias** transiciones de salida |
| **Exclusión mutua** | Una plaza recurso con 1 token compartida por dos secciones críticas |
| **Recurso con N instancias** | Plaza con N tokens |
| **Buffer acotado** | Plazas `llenos` y `vacíos` complementarias |

Ejemplos completos en [[24 Modelado clásico con RdP]].

## 🎤 Preguntas de coloquio
- ¿Diferencia entre RdP ordinaria y generalizada? ¿Y pura?
- ¿Qué es un arco inhibidor? ¿Qué pasa con los tokens de esa plaza al disparar?
- Defina grafo de estado y grafo de eventos. ¿Cuál tiene conflictos y cuál tiene sincronizaciones?
- ¿Qué es una RdP de libre elección?
- ¿Qué aporta una RdP coloreada? ¿Es más potente que una ordinaria?
