---
tags: [pcyp, coloquio, modulo3, rdp]
---
# Modelado clásico con RdP
↩ [[00 Índice Coloquio PCyP]]

> [!tip] Para el coloquio
> Conviene saber **dibujar** estos modelos en el pizarrón y decir sus **invariantes**.

## Exclusión mutua (dos procesos)
```
Proceso A:  A_idle → [A_pide] → A_SC → [A_sale] → A_idle
Proceso B:  B_idle → [B_pide] → B_SC → [B_sale] → B_idle
Recurso:    mutex (1 token) → entrada de A_pide y B_pide; salida de A_sale y B_sale
```
- P-invariante: **A_SC + B_SC + mutex = 1**, es decir, exclusión mutua.
- `A_pide` y `B_pide` están en **conflicto estructural** por `mutex`.
- Con N tokens en `mutex`: hasta N procesos a la vez (semáforo contador).

## Productor-consumidor con buffer acotado (N)
![[img/prodcons_rdp_pipe.jpg]]

- Plazas: `vacios` (N tokens), `llenos` (0), `mutex` (1), más los estados del productor y del consumidor.
- `producir` consume `vacios` y `mutex` y produce `llenos` y `mutex`; `consumir` hace lo inverso.
- P-invariante: **vacios + llenos (+ en_uso) = N**. Plazas complementarias.

## Lectores-escritores
- La plaza `recurso` tiene K tokens (K = máximo de lectores).
- Un lector toma **1** token; un escritor toma **K** (arco de peso K), así que excluye a todos.
- Variante con **arco inhibidor**: el escritor entra solo si `leyendo = 0`.

## Filósofos comensales (5)
![[img/rdp_filosofos_enunciado.jpg]]
![[img/rdp_filosofos.jpg]]

- Una plaza por tenedor (1 token) y, por filósofo, las plazas `pensando` y `comiendo`.
- `tomar_i` necesita los tenedores i e i+1 (**sincronización**: los toma **los dos a la vez**). Así se modela la solución
  sin deadlock.
- Si se modela "tomar izquierdo" y "tomar derecho" por separado, el grafo de marcado muestra el **marcado de
  deadlock**: todos con el izquierdo.
- P-invariantes: `tenedor_i + comiendo_i + comiendo_{i-1} = 1`, y `pensando_i + comiendo_i = 1`.

## Barbería (caso de la filmina, modelado en PIPE)
![[img/rdp_barberia_pipe.jpg]]

*n* barberos, *m* bancos de espera, una caja.
- Los clientes entran de a uno.
- Si los barberos y los bancos están ocupados, el cliente se va (**conflicto** entre "sentarse" e "irse", resuelto con
  un **arco inhibidor** o con plazas complementarias de bancos libres).
- Para cobrar, un barbero atiende la caja y no puede cortar mientras tanto (**recurso compartido**).
- Atención **por demanda**: no se respeta el orden de llegada.
- Para analizar: P-invariantes (bancos libres + ocupados = m; barberos libres + cortando + cobrando = n), vivacidad y deadlock.

## Sistema de procesamiento de pagos (TP Final)
![[img/tp_red.png]]
*La red del TP Final en PIPE.*

Un ruteo en conflicto (P1 → T1, T4, T6), dos recursos compartidos (P7 gateway, P8 antifraude), un **join** en P9.
Ver [[33 TP Final - Guía de estudio (mi código)]].

## 🎤 Preguntas de coloquio
- Dibuje una RdP de exclusión mutua y dé su P-invariante.
- Modele productor-consumidor con buffer acotado. ¿Cuál es el invariante?
- ¿Cómo modela lectores-escritores? ¿Para qué sirve el arco de peso K o el inhibidor?
- ¿Cómo se ve el deadlock de los filósofos en el grafo de marcado? ¿Cómo lo evita en la red?
