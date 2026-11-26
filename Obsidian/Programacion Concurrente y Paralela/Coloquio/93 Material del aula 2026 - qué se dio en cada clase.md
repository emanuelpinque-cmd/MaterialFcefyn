---
tags: [pcyp, coloquio, indice, material]
creado: 2026-11-26
---
# 📚 Material del aula 2026: qué se dio en cada clase
↩ [[00 Índice Coloquio PCyP]]

Sacado de las tablas verdes **Teórico / Práctico** de cada sección del aula virtual (descargado el 2026-11-26).
Los archivos están en el HDD:
`/mnt/hdd0/Facultad/Programacion_Concurrente_y_Paralela/Material_Aula_2026/Descarga_LEV_2026-11-26/`
(el número del principio de cada nombre de archivo es el de la columna **#**; `indice.json` tiene el detalle).
Los videos (mp4) no se descargaron.

| Semana | Teórico | Práctico | Notas del vault |
|---|---|---|---|
| **3-7 ago** | Introducción a la Programación Concurrente (#01) | UML 2020 (#02), Ejercicio 1 (#03), Conceptos Java (#04) | [[01 Concurrencia, paralelismo, procesos e hilos]], [[02 Estados de procesos e hilos]], [[14 Corrección, testing y modelado]], [[44 UML para sistemas concurrentes]] |
| **17-21 ago** | Lenguajes, Gramáticas y Autómatas, parte I (#11, filminas 1-30) | UML 2025 (#12), Java Conceptos Básicos (#13), Creación de hilos (#14) | [[10 Lenguajes, gramáticas y jerarquía de Chomsky]], [[11 Autómatas - finitos, Mealy, Moore, pila, Turing]], [[40 Java - hilos, ciclo de vida, interrupt, sleep, join]] |
| **24-28 ago** | Lenguajes, Gramáticas y Autómatas, parte II (#15, filminas 30-89) | Clase 2: Calculator, dos hilos y sección crítica (#16) | [[11 Autómatas - finitos, Mealy, Moore, pila, Turing]], [[03 Problemas de la concurrencia - carrera, sección crítica, atomicidad]] |
| **31 ago-4 set** | RdP Clase 1 (#17) y **Sincronización basada en memoria: synchronized y semáforos** (#18) | Sección crítica, synchronized, Locks (#19) | [[04 Exclusión mutua - requisitos y mecanismos]], [[05 Semáforos]], [[20 Redes de Petri - definición, disparo, ecuación de estado]], [[41 Java - synchronized, wait-notify, Locks, Condition]] |
| **7-11 set** | RdP Clase 1 (#20) y **RdP Clase 2: propiedades** (#21) | Interrupt, Sleep, Join (#22) | [[21 Tipos de RdP y estructuras particulares]], [[22 Propiedades de las RdP]], [[40 Java - hilos, ciclo de vida, interrupt, sleep, join]] |
| **21-27 set** | **Monitores** (#23) | ThreadFactory y Executors (#24); diagramas de secuencia del monitor (#25, #26) | [[06 Monitores]], [[43 Java - ThreadFactory y Executors]] |
| **28 set-2 oct** | RdP Clase 2 (sigue, #27) | — | **1.er parcial (29/09)** → [[92 Parciales 2026 - mis respuestas comentadas]] |
| **5-9 oct** | RdP Temporales (#30), paper ecuación de estado generalizada (#34) | Diagramas de secuencia del monitor sin y con tiempo (#28, #29), Daemon (#31), Tickets (#32), PrintQueue (#33) | [[25 RdP no autónomas y RdP con tiempo]], [[30 Monitor de concurrencia basado en RdP]] |
| **12-16 oct** | — | Clase 7: Daemons, ThreadLocal (#35); Expresiones regulares (#36); entrega TP1 | [[12 Expresiones regulares]], [[43 Java - ThreadFactory y Executors]] |
| **26-30 oct** | — | Material audiovisual clase práctica 11; representación del TP1 | [[31 Cantidad y responsabilidad de hilos]] |
| **2-6 nov** | Simuladores PETRINATOR y Snoopy; videos de RdP temporales y monitor temporal | — | **2.º parcial (03/11)** → [[92 Parciales 2026 - mis respuestas comentadas]] |
| **17 nov** | Recuperatorios 1.º y 2.º | — | |

## Lo que **no** se dio (aunque esté en el programa analítico)
Arquitecturas SIMD/MIMD y micronúcleos; soluciones de exclusión mutua por software (Dekker, Peterson) y por hardware
(test-and-set); paso de mensajes como tema propio (solo 4 filminas de send/receive); condiciones de Coffman y
estrategias contra el deadlock (banquero solo nombrado); Fork/Join y virtual threads; RdP estocásticas (solo
nombradas). **Ningún parcial 2020-2026 preguntó estos temas.**

## Parciales viejos (en la PC)
`/mnt/hdd0/Facultad/Programacion_Concurrente_y_Paralela/Parciales/Parciales/` (`Primer Parcial/`, `Segundo parcial /`):
revisiones de intento 2020, 2021 (+ recuperatorios) y 2023; fotos de 2020 (jpg). Las preguntas que se repiten están
resumidas en [[90 Banco de preguntas de coloquio]] (sección G).
