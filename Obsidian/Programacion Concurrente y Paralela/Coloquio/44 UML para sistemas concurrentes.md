---
tags: [pcyp, coloquio, uml]
---
# UML para sistemas concurrentes
↩ [[00 Índice Coloquio PCyP]]

## Diagrama de clases
- **Clase**: nombre, atributos y métodos, con visibilidad `+` público, `-` privado, `#` protegido y `~` paquete.
  Lo estático va subrayado; las clases e interfaces abstractas, en cursiva o con `<<interface>>`.
- **Relaciones**:
  - **Asociación**: línea, con navegabilidad (flecha) y multiplicidad.
  - **Agregación**: rombo vacío. El todo y la parte tienen vidas independientes.
  - **Composición**: rombo lleno. La parte no existe sin el todo.
  - **Herencia / generalización**: triángulo vacío, línea continua.
  - **Realización**: triángulo vacío, línea **punteada** (`Monitor` implementa `MonitorInterface`).
  - **Dependencia**: flecha punteada (usa o crea).
- En un TP con monitor: `Main` crea `Monitor`, `RedDePetri`, `Politica` e hilos `Disparador`; `Monitor` implementa
  `MonitorInterface` y está asociado con `RedDePetri`, `Politica` y `Registro`.

## Diagrama de secuencia
![[img/uml_secuencia_ejemplo.jpg]]
![[img/uml_critical_region.jpg]]
*Fragmento combinado critical: la región se ejecuta atómicamente.*

- **Líneas de vida** (objetos) con barras de activación; **mensajes** síncronos (flecha llena), asíncronos (flecha
  abierta) y de retorno (punteada).
- **Fragmentos combinados**: `alt` (if/else), `opt`, `loop`, `par` (paralelo), `critical` (región crítica, útil para
  concurrencia), `break`.
- El TP pide el diagrama del **disparo de una transición en el monitor, mostrando la política**: `fireTransition` →
  lock → ¿sensibilizada? → política → disparar → señalizar → unlock.
- Ejemplos de la cátedra: monitor completo, cálculo de disparo, monitor con y sin tiempo, Cinema TicketOffices,
  PrintQueue, Daemon (Modelio, Visual Paradigm).

## 🎤 Preguntas de coloquio
- Diferencia entre agregación y composición.
- ¿Qué representa `alt`, `loop` y `par` en un diagrama de secuencia?
- Explique su diagrama de secuencia del monitor: ¿dónde interviene la política?
