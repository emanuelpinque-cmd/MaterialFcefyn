---
tags: [pcyp, coloquio, modulo2]
---
# Problemas de la concurrencia: carrera, sección crítica, atomicidad
↩ [[00 Índice Coloquio PCyP]]

## Acción atómica e intercalado (interleaving)
- **Acción atómica**: se ejecuta *completa o no se ejecuta*, sin que otro hilo observe estados intermedios.
- `x++` **no es atómica**: son tres pasos (leer `x`, sumar 1, escribir `x`).
- Un programa concurrente se analiza como el **conjunto de todos los intercalados posibles** de sus acciones atómicas.
  Si alguno da un resultado incorrecto, el programa es incorrecto, *aunque ande bien 1000 veces*.

## Condición de carrera (race condition)
![[img/java_synchronized_salida.jpg]]
*Práctico Synchronized: con synchronized el total da los 480 esperados; sin él, cada corrida da otro número.*

El resultado depende del **orden relativo** de ejecución de los hilos que acceden a datos compartidos y al menos uno escribe.

> [!example] Ejemplo clásico (pregunta del 1.er parcial)
> Con `x = 2`, dos hilos hacen `x++`. Ambos leen 2, ambos calculan 3, ambos escriben 3. El resultado es **3 en vez de 4**:
> se perdió una actualización (*lost update*).

Otros: *check-then-act* (`if (!map.containsKey(k)) map.put(k, v)`) e inicialización perezosa no segura.

## Sección crítica (SC)
Fragmento de código que accede a recursos compartidos y **no debe ser ejecutado por más de un hilo a la vez**.

### Requisitos de una solución correcta al problema de la SC
1. **Exclusión mutua**: como máximo un hilo dentro de la SC.
2. **Progreso**: si nadie está en la SC y hay interesados, la decisión de quién entra no puede postergarse
   indefinidamente ni depender de los que están fuera.
3. **Espera acotada** (ausencia de inanición): hay un límite de veces que otros pueden entrar antes que un hilo que ya lo pidió.
4. **Sin suposiciones** sobre velocidades relativas ni cantidad de CPUs.

Estructura típica: `protocolo de entrada → SC → protocolo de salida → sección no crítica`.

## Cómo se protegen los recursos compartidos
Con **exclusión mutua** sobre la SC:
- con **primitivas del SO o del lenguaje**: [[05 Semáforos]], [[06 Monitores]], `synchronized` y `Lock` → [[41 Java - synchronized, wait-notify, Locks, Condition]].
- o **evitando compartir**: variables locales (viven en la pila de cada hilo), `ThreadLocal`.
- Requisitos de la exclusión mutua → [[04 Exclusión mutua - requisitos y mecanismos]].

> [!tip] Cómo ayuda un lock (pregunta del parcial)
> El lock garantiza **exclusión mutua**: solo el hilo que lo posee ejecuta la SC. Los demás se bloquean hasta que se
> libere. Así las secuencias leer-modificar-escribir se vuelven **atómicas** respecto de los otros hilos y desaparece la
> carrera. En Java además establece una relación *happens-before*, lo que da **visibilidad** de las escrituras.

## Sincronización por condición
Además de la exclusión mutua, un hilo puede tener que **esperar a que se cumpla una condición** (buffer no vacío,
recurso libre). Se resuelve con variables de condición, semáforos, `wait/notify` y `Condition`. En las RdP corresponde
a la **sensibilización** de una transición.

## Problemas de vivacidad
| Problema | Qué pasa |
|---|---|
| **Deadlock** | Hilos bloqueados esperando recursos que tienen otros del mismo conjunto. Nadie avanza. |
| **Livelock** | Los hilos cambian de estado (por ejemplo, ceden el turno) pero ninguno progresa. |
| **Inanición** (starvation) | Un hilo nunca obtiene el recurso porque siempre se elige a otro. |

Detalle en [[08 Interbloqueo (deadlock) e inanición]].

## 🎤 Preguntas de coloquio
- Describa qué problemas surgen si no se protege una sección crítica. Dé un ejemplo.
- ¿Por qué distintas corridas de un programa con acciones no atómicas dan resultados distintos?
- ¿Qué requisitos debe cumplir una solución al problema de la sección crítica?
- ¿Cómo se protegen los recursos compartidos?
- ¿Diferencia entre exclusión mutua y sincronización por condición?
