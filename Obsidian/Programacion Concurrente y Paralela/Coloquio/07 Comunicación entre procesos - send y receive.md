---
tags: [pcyp, coloquio, modulo2]
actualizado: 2026-11-26
fuente: "Teórico 'Introducción a la Programación Concurrente', filminas 'Interacción entre procesos' y 'Sincronización'"
---
# Comunicación entre procesos: send y receive
↩ [[00 Índice Coloquio PCyP]]

> [!note] Alcance
> En 2026 esto se vio **solo** como parte de la Introducción (unas 4 filminas). No hubo clase de paso de mensajes ni
> preguntas en los parciales. Alcanza con saber lo de abajo.

## Mecanismos de interacción
Los programas concurrentes están formados por procesos que necesitan **interactuar** y **colaborar** hacia un
objetivo común. Hay dos mecanismos:
- **Memoria compartida**: variables comunes, protegidas con secciones críticas, semáforos o monitores (lo que usamos
  en todo el cursado).
- **Pasaje de mensajes**: primitivas `send` y `receive`, provistas por el lenguaje o por el núcleo del SO.

## Niveles de conocimiento entre procesos
1. **No se conocen**: compiten por recursos (los arbitra el SO).
2. **Conocimiento indirecto**: no conocen los identificadores de los otros, pero **cooperan por un objeto común**
   (por ejemplo, variables compartidas).
3. **Conocimiento directo**: se comunican por **identificador** de proceso y trabajan juntos.

## Sincronización en el paso de mensajes
El receptor no puede recibir un mensaje hasta que alguien lo envíe. Hay que decidir qué pasa después de cada primitiva:
- `send`: el emisor **se bloquea** hasta que el mensaje se recibe, **o no** se bloquea.
- `receive`: si ya hay un mensaje, lo toma y sigue. Si no hay, **se bloquea** hasta que llegue, **o** sigue de largo
  y abandona el intento.

| Combinación | Nombre / uso |
|---|---|
| Send bloqueante + receive bloqueante | **Rendezvous** (cita): los dos se esperan |
| Send no bloqueante + receive bloqueante | **La más útil** (por ejemplo, un servidor que espera pedidos) |
| Send no bloqueante + receive no bloqueante | Nadie espera |

- El `send` no bloqueante es el más natural, pero tiene un riesgo: un error puede hacer que el proceso **genere
  mensajes sin parar**.
- El `receive` bloqueante es el más natural: quien pide un dato normalmente lo necesita para seguir.

## Relación con lo que vimos
- El rendezvous es la misma idea que la **composición por rendez-vous** de RdP: dos subredes que comparten una
  transición → [[23 Análisis - grafo de marcado, cobertura, invariantes, sifones]].
- Las RdP con tiempo modelan el **timeout en una comunicación** (para no esperar infinito) → [[25 RdP no autónomas y RdP con tiempo]].

## 🎤 Preguntas de coloquio
- ¿Qué mecanismos de interacción entre procesos conoce?
- ¿Qué combinaciones de send/receive bloqueante existen? ¿Cuál es la más útil y por qué?
- ¿Qué es un rendezvous?
