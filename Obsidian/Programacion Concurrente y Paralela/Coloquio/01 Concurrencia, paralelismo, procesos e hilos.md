---
tags: [pcyp, coloquio, modulo1]
---
# Concurrencia, paralelismo, procesos e hilos
↩ [[00 Índice Coloquio PCyP]]

## Definiciones clave
- **Programa secuencial**: un único flujo de control. Las instrucciones se ejecutan en un orden total.
- **Programa concurrente**: dos o más flujos de control (procesos o hilos) que **pueden** ejecutarse superpuestos en el
  tiempo y que interactúan (comparten datos o se sincronizan). El orden es **parcial**.
- **Concurrencia** es una propiedad del *diseño*: hay actividades lógicamente simultáneas.
  **Paralelismo** es una propiedad de la *ejecución*: esas actividades se ejecutan *físicamente* al mismo tiempo en
  varios procesadores o núcleos.
  - Con 1 CPU puede haber concurrencia (por *interleaving*: el planificador intercala), pero no paralelismo.
  - Paralelismo implica concurrencia; la inversa no.
- **Proceso**: programa en ejecución con **su propio espacio de direcciones** (código, datos, heap, pila), recursos del
  SO (archivos, sockets) y al menos un hilo. Es la unidad de *propiedad de recursos*.
- **Hilo (thread)**: flujo de ejecución dentro de un proceso. Es la unidad de *planificación*. Tiene **pila, PC y
  registros propios** y **comparte** con los otros hilos del proceso el código, el heap y los recursos abiertos.
  - Crear y conmutar hilos es más barato que hacerlo con procesos, y la comunicación por memoria compartida es directa.
  - Pero compartir memoria es justamente lo que genera los [[03 Problemas de la concurrencia - carrera, sección crítica, atomicidad|problemas de concurrencia]].
- Estados, BCP y ventajas de los hilos sobre los procesos → [[02 Estados de procesos e hilos]].

## ¿Por qué concurrencia?
![[img/race_ejemplo_codigo.jpg]]
*Ejemplo de la Introducción: dos hilos que tocan y1, y2 e in_critical; el resultado depende del interleaving.*

1. **Rendimiento**: aprovechar varios núcleos (paralelismo real).
2. **Throughput y latencia**: superponer E/S con cómputo, porque mientras un hilo espera disco o red otro calcula.
3. **Modelado natural**: los [[13 Sistemas reactivos y dirigidos por eventos|sistemas reactivos]] y embebidos tienen
   actividades intrínsecamente simultáneas (sensores, actuadores, protocolos).
4. **Capacidad de respuesta**: interfaces de usuario, servidores.

## Costos y "patologías" de la concurrencia
- **No determinismo**: el resultado puede depender del intercalado → bugs que no se reproducen.
- **Condiciones de carrera**, **interbloqueo**, **inanición** y **livelock** → [[08 Interbloqueo (deadlock) e inanición]].
- **Verificación difícil**: el testing muestra la *presencia* de errores, nunca su *ausencia* (Dijkstra). La
  verificación automática tiene límites teóricos (problema de la parada, indecidibilidad) y prácticos (explosión de
  estados). Por eso se usan **modelos formales** como las [[20 Redes de Petri - definición, disparo, ecuación de estado|Redes de Petri]].
- **Sistemas críticos**: Therac-25, Ariane 5 (conversión de 64 bits a 16 bits), Mars Climate Orbiter (unidades
  mezcladas), misil Patriot (error de redondeo). Son ejemplos de la cátedra sobre por qué hay que garantizar corrección.

## Historia (Dijkstra)
- 1965: plantea el **problema de la exclusión mutua** para *n* procesos e introduce la noción de **sección crítica**.
- 1968: *Cooperating Sequential Processes*, origen de la programación concurrente. Propone los **semáforos**, identifica
  el **deadlock**, presenta el **algoritmo del banquero** y los **filósofos comensales**.
- Monitores: Dijkstra (1971) → Brinch Hansen (1973) → Hoare (1974). Ver [[06 Monitores]].
- Redes de Petri: Carl Adam Petri, tesis de 1962.

## 🎤 Preguntas de coloquio
- ¿Diferencia entre concurrencia y paralelismo? ¿Puede haber concurrencia con un solo núcleo?
- ¿Qué comparte un hilo con los demás hilos de su proceso y qué tiene propio?
- ¿Por qué un programa concurrente puede dar resultados distintos en distintas corridas?
  (Intercalado de acciones no atómicas, ver [[03 Problemas de la concurrencia - carrera, sección crítica, atomicidad]].)
- Enumere dos limitaciones de la verificación automática de software.
  (Indecidibilidad o problema de la parada, y explosión del espacio de estados. Ojo: "el testing no garantiza ausencia de errores" es una limitación del *testing*, como corrigieron en el parcial.)
