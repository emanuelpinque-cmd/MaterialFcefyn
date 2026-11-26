---
tags: [pcyp, coloquio, lenguajes]
---
# Expresiones regulares
↩ [[00 Índice Coloquio PCyP]]

## Definición formal (sobre Σ)
- ∅, Λ y cada `a ∈ Σ` son ER.
- Si r y s son ER, también lo son **r | s** (unión), **rs** (concatenación) y **r\*** (clausura de Kleene). Además
  r⁺ = rr\* y r? = r | Λ.
- **Teorema de Kleene**: las ER describen exactamente los **lenguajes regulares**, es decir, los que reconocen los
  autómatas finitos.

## Sintaxis práctica (Java `java.util.regex`)
| Elemento | Significado |
|---|---|
| `.` | cualquier carácter |
| `[abc]` `[^abc]` `[a-z]` | clase de caracteres y su negación |
| `\d` `\w` `\s` | dígito, carácter de palabra, espacio |
| `*` `+` `?` `{n,m}` | cuantificadores **greedy** |
| `*?` `+?` `??` | cuantificadores **lazy** (perezosos): toman lo mínimo |
| `^` `$` | inicio y fin |
| `( )` | **grupo de captura** (`$1`, `group(1)`) |
| `(?: )` | grupo sin captura |
| `(?= )` `(?! )` | lookahead positivo y negativo (no consumen caracteres) |
| `a\|b` | alternativa |

```java
Pattern p = Pattern.compile("T0(.*?)T1(.*?)T2(.*?)T3(.*?)T9");
Matcher m = p.matcher(log);
while (m.find()) { ... m.group(1) ... }
String resto = log.replaceFirst(p.pattern(), "$1$2$3$4");
```

## Aplicación en el TP: verificar invariantes de transición
![[img/regex_rdp_tinvariantes.jpg]]
![[img/regex_rdp_analisis.jpg]]
*Práctico Expresiones Regulares: T-invariantes de PIPE y la regex que los verifica en el log.*

El log de disparos es una cadena como `T0T1T0T6T2...`. Cada **T-invariante** es un patrón con transiciones
**intercaladas** de otros invariantes, que se capturan con grupos *lazy*. El algoritmo:
1. buscar un invariante,
2. **eliminarlo conservando lo intercalado** (reemplazar por `$1$2...`),
3. repetir hasta que no haya coincidencias,
4. si el **residuo queda vacío**, todos los invariantes se completaron.

Detalle fino: hay que emparejar cada T0 con **su** ruteo. En el TP Final se usó `T0((?:(?!T1|T4|T6)T\d)*?)T1...`, un
lookahead negativo para que entre el T0 y el inicio del flujo no haya otro inicio de flujo (orden FIFO).
Ver [[33 TP Final - Guía de estudio (mi código)]].

Herramientas de práctica: regex101, debuggex (la recomienda el enunciado).

## 🎤 Preguntas de coloquio
- ¿Qué es una expresión regular? ¿Qué lenguajes describe? ¿Qué autómata es equivalente?
- ¿Diferencia entre cuantificador greedy y lazy? ¿Por qué el lazy en el TP?
- ¿Cómo verificó los invariantes de transición con regex? ¿Qué significa que quede un residuo?
