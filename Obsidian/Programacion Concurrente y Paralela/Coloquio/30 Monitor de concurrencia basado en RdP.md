---
tags: [pcyp, coloquio, monitor, rdp]
---
# Monitor de concurrencia basado en RdP (el de la cátedra)
↩ [[00 Índice Coloquio PCyP]] · base: [[06 Monitores]], [[20 Redes de Petri - definición, disparo, ecuación de estado]], [[25 RdP no autónomas y RdP con tiempo]]

## Idea central
**La RdP es la lógica del monitor.** En lugar de programar a mano condiciones (`while (buffer.lleno()) wait()`), el
monitor **pregunta a la red** si la transición que el hilo quiere disparar está sensibilizada. Así se separan:
1. la **lógica** (el modelo): la RdP con su marcado y sus matrices;
2. la **política**: qué transición se elige cuando hay varias posibles (resuelve conflictos);
3. las **colas** de condición;
4. las **acciones** que hacen los hilos fuera del monitor.

> [!important] Pregunta del 2.º parcial
> **¿Cómo se relacionan las transiciones con las variables de condición?** Con una **relación biunívoca**: **una cola
> de condición por transición**. El hilo que no puede disparar Tᵢ espera en la cola de Tᵢ.

## Componentes (según los diagramas de secuencia de la cátedra)
> [!example]- Diagramas de secuencia de la cátedra (material del aula, 5-9 oct)
> ![[img/seq_monitor_sin_tiempo.jpg]]
> ![[img/seq_monitor_con_tiempo.jpg]]

`GestorDeMonitor` (o `Monitor`), `Mutex`, `RdP`, `Colas`, `Politicas`.

## Algoritmo de `dispararTransicion(t)` ("monitor completo")
```text
mutex.acquire()
k = true
while (k):
    k = rdp.disparar(t)                 // ¿sensibilizada (y en ventana de tiempo)? → dispara y actualiza el marcado
    if k:
        Vs = rdp.sensibilizadas()       // vector de transiciones sensibilizadas
        Vc = colas.quienesEstan()       // vector de transiciones con hilos esperando
        m  = Vs AND Vc
        if m != 0:
            c = politica.cual(m)        // la política elige una
            colas.release(c)            // despierta a ese hilo: le PASA el monitor
            return                      // este hilo sale SIN liberar el mutex
        else:
            k = false                   // nadie para despertar
    else:
        mutex.release()
        colas.acquire(t)                // duerme en la cola de t
        // al despertar ya tiene el monitor (se lo pasó quien lo señalizó): k = true, reintenta
mutex.release()
```
- El despertado hereda el monitor sin competir con la entrada. Es una política tipo **signal and exit / urgent**: se le
  da prioridad al hilo cuya condición ya se cumple, lo que evita la postergación indefinida.
- **m = Vs ∧ Vc** es el núcleo: solo se despierta a quien **puede** avanzar, así que no hay despertares inútiles.

## Cálculo del disparo con tiempo (diagrama "Cálculo de Disparo")
![[img/seq_calculo_disparo.jpg]]

1. `estaSensibilizado()` y `testVentanaTiempo()`: **α < (ahora − timeStamp) < β** y **no hay otro hilo esperando**
   esa transición.
2. Si está en ventana: se dispara.
3. Si es **antes de la ventana**: `mutex.release()`, `setEsperando()`, `sleep(timeStamp + α − ahora)` y después se
   reintenta. **Libera el mutex antes de dormir** para no bloquear a los demás hilos.
4. Al disparar: `estado = estado + columna(I, t)`; se recorren las columnas para **actualizar las sensibilizadas** y
   **poner un nuevo timeStamp** a las que recién se sensibilizaron. Se resetea `esperando`.

## Requisitos del enunciado del TP Final (2026)
- La interfaz `MonitorInterface { boolean fireTransition(int transition); }` es el **único método público**.
- El monitor tiene que ser **agnóstico a la red**: si se cambia la RdP, el monitor no cambia. No puede tener
  referencias a transiciones particulares; eso va en la `RedDePetri` y en la `Politica`.
- Los **P-invariantes se verifican después de cada disparo** y los **T-invariantes con regex** sobre el log.
- El programa **termina**: no quedan hilos vivos.

## Cómo lo resolvimos en el TP Final (comparación)
- `ReentrantLock(true)` como mutex justo, con **una `Condition` por transición** (relación biunívoca).
- Conflicto estructural: transiciones que comparten una plaza de entrada. Si hay más de una candidata sensibilizada
  con hilo interesado, **la política elige** y la decisión se **memoriza hasta el próximo disparo**, para que los
  hilos no se pasen el turno indefinidamente (livelock).
- Tiempo: si `falta > 0`, se hace `unlock → sleep(falta) → lock`.
- Fin: al llegar a 200 invariantes, `signalAll` en todas las colas y `fireTransition` devuelve `false`.

Detalle en [[33 TP Final - Guía de estudio (mi código)]].

## 🎤 Preguntas de coloquio
- ¿Qué rol cumple la RdP dentro del monitor? ¿Qué ganamos frente a un monitor "a mano"?
- ¿Cómo se relacionan transiciones y variables de condición?
- Explique `m = Vs AND Vc`. ¿Qué pasa si m = 0?
- ¿Por qué el hilo despertado no compite por el mutex? ¿Qué política de señalización es?
- ¿Por qué el hilo que espera la ventana temporal libera el mutex antes de dormir?
- ¿Por qué el monitor tiene que ser agnóstico a la red? ¿Dónde quedan la política y las transiciones concretas?
