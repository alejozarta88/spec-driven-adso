# spec-driven-adso

Especificaciones de los proyectos de software de la ficha **3466032 — Análisis y Desarrollo de
Software**, del Centro para el Desarrollo Tecnológico de la Construcción y la Industria, Regional
Quindío, SENA.

Cada carpeta de `proyectos/` contiene un `SPEC.md`: el documento que define qué hace un sistema,
para quién, cómo está construido por dentro y cuánto cuesta — **antes** de escribir código. Eso es
spec-driven development, y es como se especifica el software en la industria.

👉 **[Ver las especificaciones publicadas](https://alejozarta88.github.io/spec-driven-adso/)**

---

## Por qué un spec y no un informe

Un informe cuenta lo que alguien hizo. Un spec le sirve a quien va a construir el sistema.

La diferencia no es de formato: es de destinatario. El informe se escribe para que lo califiquen.
El spec se escribe para que otra persona —o un agente de IA— pueda tomarlo y construir el producto
sin tener que preguntarte nada. Si tu spec deja dudas, el spec está incompleto, y eso se nota al
leerlo.

Por eso esta es la forma de entrega que mejor evidencia las dos competencias de análisis del
programa:

| Competencia | Qué pide | Dónde vive en el spec |
|---|---|---|
| **220501093** · Evaluar requisitos de la solución de software | Analizar y documentar requisitos con metodologías y estándares | Secciones 1 a 3 y 6 |
| **220501094** · Estructurar la propuesta técnica de la solución | Proponer, comparar y costear la solución | Secciones 4 y 5 |
| **240201528** · Razonar cuantitativamente | Sustentar con números, ecuaciones y algoritmos | Sección 5 |

---

## Cómo se lee un spec

Todos tienen las mismas seis secciones, en el mismo orden:

1. **El problema** — qué resuelve, de quién es el problema y cómo se averiguó
2. **Quién lo usa y qué hace** — historias de usuario y casos de uso
3. **Cómo funciona por dentro** — diagrama de actividades y modelo de dominio
4. **El producto** — las pantallas y la ficha técnica
5. **Cuánto cuesta y por qué** — stack, comparación, presupuesto, la ecuación y el algoritmo
6. **Qué se revisó** — la lista de chequeo aplicada y qué se ajustó

Empieza por el ejemplo completo:
**[`proyectos/recoleccion-cafe/SPEC.md`](proyectos/recoleccion-cafe/SPEC.md)**.

---

## Cómo participo

Hay dos formas, y **las dos valen igual**.

### Si solo quieres entregar

Escribe tu spec a partir de [`plantilla/SPEC.md`](plantilla/SPEC.md) y súbelo a la actividad que
corresponda en Zajuna. El instructor lo publica aquí con tu nombre, si lo autorizas.

No necesitas cuenta de GitHub ni saber git.

### Si quieres hacerlo tú

Haz un *fork*, crea tu carpeta en `proyectos/` y abre un *pull request*. El paso a paso completo
está en [`CONTRIBUTING.md`](CONTRIBUTING.md) — toma unos quince minutos la primera vez.

Esto no da nota adicional. Da otra cosa: un pull request en un repositorio público, con tu nombre,
que puedes mostrar en una entrevista.

---

## Sobre los datos personales

Este repositorio es público. En cumplimiento de la **Ley 1581 de 2012**, el nombre de un aprendiz
aparece en su spec **solo si lo autorizó de forma expresa**. Quien prefiera no aparecer, su spec se
publica con el nombre del proyecto y sin autoría, o no se publica. Para pedir que se retire un
spec, basta con escribirle al instructor o abrir un *issue*.

Ningún spec de este repositorio contiene documentos de identidad, correos personales, teléfonos ni
calificaciones.

---

## Quién mantiene esto

**Mario Alejandro Zarta Arias** — instructor técnico y director de grupo, ficha 3466032.
Centro para el Desarrollo Tecnológico de la Construcción y la Industria · Regional Quindío · SENA.

El contenido de los specs es de sus autores. El andamiaje del repositorio se publica bajo
[licencia MIT](LICENSE).
