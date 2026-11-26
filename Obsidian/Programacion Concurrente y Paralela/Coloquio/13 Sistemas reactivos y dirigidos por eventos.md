---
tags: [pcyp, coloquio, lenguajes]
---
# Sistemas reactivos y dirigidos por eventos
↩ [[00 Índice Coloquio PCyP]]

## Tres clases de sistemas (según la filmina)
- **Transformacionales**: calculan; la salida está disponible **al terminar** y el estado final no importa (por ejemplo, un compilador).
- **Interactivos**: interactúan continuamente con el entorno, pero **a su propio ritmo** (un SO interactivo, una base de datos).
- **Reactivos**: responden **continuamente** al entorno **a la velocidad que impone el entorno**. Son procesos **no
  terminantes** basados en estados y suelen tener requisitos de **tiempo real** y varios procesos concurrentes.
  Ejemplos: embebidos, control, supervisión, procesamiento de señales, protocolos, interfaces hombre-máquina.

## Arquitectura dirigida por eventos (EDA)
![[img/arquitectura_dirigida_eventos.jpg]]

Patrón de producción, **detección, consumo y reacción** a eventos.
- Lo que circula es la **notificación del evento** (un mensaje), no el hecho en sí.
- **Emisores** y **consumidores**: el consumidor reacciona apenas llega el evento; puede filtrar, transformar o reenviar.
- Es adecuada para entornos **impredecibles y asíncronos**.

## Modelado
- Autómatas de Mealy y Moore → [[11 Autómatas - finitos, Mealy, Moore, pila, Turing]].
- **RdP no autónomas** (sincronizadas con eventos externos, interpretadas, temporales) → [[25 RdP no autónomas y RdP con tiempo]].
- Implementación: hilos más un monitor guiado por la RdP → [[30 Monitor de concurrencia basado en RdP]].

## 🎤 Preguntas de coloquio
- ¿Qué distingue a un sistema reactivo de uno transformacional y de uno interactivo?
- ¿Qué es una arquitectura dirigida por eventos?
- ¿Cómo se modela un sistema reactivo con RdP?
