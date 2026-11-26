---
tags: [pcyp, coloquio, modulo2]
actualizado: 2026-11-26
fuente: "Teórico 'Introducción' y 'Sincronización basada en memoria compartida' (clase 31 ago al 4 set); práctico Synchronized-Locks"
---
# Exclusión mutua: requisitos y mecanismos
↩ [[00 Índice Coloquio PCyP]] · antes: [[03 Problemas de la concurrencia - carrera, sección crítica, atomicidad]] · después: [[05 Semáforos]], [[06 Monitores]]

## Competencia por recursos: los tres problemas de control
Cuando varios procesos compiten por el mismo recurso hay que resolver:
1. **Exclusión mutua**: el recurso no compartible se llama **recurso crítico** y el código que lo usa, **sección
   crítica**. Solo un proceso a la vez puede estar en su sección crítica.
2. **Interbloqueo**: forzar la exclusión mutua puede provocarlo → [[08 Interbloqueo (deadlock) e inanición]].
3. **Inanición**: ejemplo de la filmina: P1 y P2 se alternan el recurso y el SO nunca se lo da a P3.

## Requisitos para la exclusión mutua (filmina, textual en espíritu)
1. Solo un proceso, de todos los que tienen secciones críticas sobre el mismo recurso, puede estar dentro a la vez.
2. Un proceso que se detiene **fuera** de su sección crítica no debe interferir con los otros.
3. Un proceso que pide entrar **no puede ser demorado indefinidamente**: ni interbloqueo ni inanición.
4. Si nadie está en la sección crítica, quien pide entrar **entra sin demora**.
5. **No se supone nada** sobre la velocidad relativa de los procesos ni sobre el número de procesadores.
6. Un proceso permanece en su sección crítica un **tiempo finito**.

## Mecanismos vistos (basados en memoria compartida)
La filmina los ordena por nivel de abstracción:

| Mecanismo | Nivel | Idea |
|---|---|---|
| **Secciones críticas** (`synchronized`) | Medio | El lenguaje ejecuta un bloque de sentencias de forma segura |
| **Semáforos** | Bajo | Componente pasivo que arbitra el acceso a un recurso → [[05 Semáforos]] |
| **Monitores** | Alto | Módulo que encapsula el recurso y su sincronización → [[06 Monitores]] |

"En esta familia de primitivas, la semántica hace referencia a la **exclusión mutua**, y la **sincronización** entre
procesos resulta de forma **indirecta**."

### En Java
![[img/synchronized_exclusion_mutua.jpg]]
*Hilo 1 toma el lock en ingresa(); hilo 2 espera para entrar a saldo().*

- Todo objeto tiene un **lock intrínseco** (cerrojo). `synchronized` en un método toma el lock del objeto (`this`);
  en un método `static`, el lock de la **clase**; en un bloque `synchronized(obj)`, el lock de `obj`.
- El lock es **reentrante**: el hilo que lo tiene puede llamar a otro método `synchronized` del mismo objeto.
- La interfaz `Lock` (`ReentrantLock`) es más flexible: `tryLock()`, modo **fair**, `ReadWriteLock`.
→ [[41 Java - synchronized, wait-notify, Locks, Condition]], [[42 Java - Semáforos, ReadWriteLock, fairness, utilidades]]

**Ejemplo de la filmina** (cuenta bancaria): `saldo()` e `ingresa()` son `synchronized`. Si el hilo 1 está en
`ingresa()`, el hilo 2 que llama a `saldo()` **espera**, porque ambos métodos usan el lock del mismo objeto.

### Cuándo sincronizar y cuándo no
- **Sí**: "en cualquier momento en el que dos o más threads acceden al mismo objeto o campo".
- **No sobresincronizar**: sincronizar solo el bloque que lo necesita, no el método entero.
- **No hace falta** si el método usa solo **variables locales**: viven en la pila, y cada hilo tiene la suya.
- No llamar operaciones bloqueantes (E/S) dentro de la sección crítica.
- Los objetos usados como lock deben ser **privados** (regla CERT LCK01-J: no sincronizar sobre objetos que puedan
  reutilizarse, como `String` literales o `Boolean`).

> [!info] Fuera de lo visto en 2026
> El programa analítico menciona soluciones por software (Dekker, Peterson) y por hardware (test-and-set,
> deshabilitar interrupciones). **No se dieron en las clases de 2026** ni aparecen en ningún parcial (2020-2026).

## 🎤 Preguntas de coloquio
- Enumere los requisitos para una solución de exclusión mutua.
- ¿Cómo se protegen los recursos compartidos? (1.er parcial 2026: "mediante secciones críticas, exclusión mutua").
- ¿Cómo ayudan los locks a prevenir condiciones de carrera? (1.er parcial 2026).
- Explique `synchronized(argumento)` y el rol del argumento.
- ¿Cuándo **no** hace falta sincronizar?
