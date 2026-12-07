<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/banner-dark.svg">
  <img src=".github/banner.svg" alt="spec-driven-adso — Primero el spec, después el código" width="100%">
</picture>

<br><br>

[![Ficha](https://img.shields.io/badge/ficha-3466032-2f6b3a?style=flat-square)](https://github.com/alejozarta88/spec-driven-adso)
[![Programa](https://img.shields.io/badge/programa-An%C3%A1lisis%20y%20Desarrollo%20de%20Software-45544a?style=flat-square)](#)
[![SENA](https://img.shields.io/badge/SENA-Regional%20Quind%C3%ADo-45544a?style=flat-square)](#)
[![Licencia](https://img.shields.io/badge/licencia-MIT-2f6b3a?style=flat-square)](LICENSE)

**Un spec define qué hace un sistema, para quién, cómo está construido por dentro y cuánto cuesta — antes de escribir código.**
Esto es spec-driven development, y es como se especifica el software en la industria.

[**Leer un spec completo**](proyectos/recoleccion-cafe/SPEC.md) · [**Escribir el tuyo**](plantilla/SPEC.md) · [**Cómo aportarlo**](CONTRIBUTING.md) · [**Ver publicados**](https://alejozarta88.github.io/spec-driven-adso/)

</div>

---

## La ruta

```mermaid
flowchart LR
  p1[1 · El problema]:::s --> p2[2 · Quién lo usa]:::s --> p3[3 · Por dentro]:::s
  p3 --> p4[4 · El producto]:::s --> p5[5 · Cuánto cuesta]:::s --> p6[6 · Qué revisé]:::s
  p6 --> fin([SPEC.md]):::f
  classDef s fill:#e7f0e6,stroke:#2f6b3a,color:#15201a
  classDef f fill:#2f6b3a,stroke:#2f6b3a,color:#ffffff
```

Seis secciones, siempre en el mismo orden. Son las mismas seis pantallas de la maqueta: si ya la
hiciste, esto es pasar su contenido a texto, no trabajo nuevo.

---

## Por qué un spec y no un informe

Un informe cuenta lo que alguien hizo. Un spec le sirve a quien va a construir el sistema.

La diferencia no es de formato: es de destinatario. El informe se escribe para que lo califiquen.
El spec se escribe para que otra persona —o un agente de IA— pueda tomarlo y construir el producto
sin tener que preguntarte nada. **Si tu spec deja dudas, el spec está incompleto**, y eso se nota
al leerlo.

<details>
<summary><b>Los cuatro errores que más se repiten</b></summary>

<br>

**1. Criterios de aceptación que no se pueden verificar.**
«Que funcione bien» no es un criterio. «Puedo registrar una entrega con el celular en modo avión»
sí lo es: o pasa o no pasa.

**2. Confundir el modelo de dominio con la base de datos.**
El modelo de dominio son los conceptos del negocio: Finca, Lote, Recolector, Entrega. No son
tablas, no llevan llaves foráneas ni tipos de SQL. Si tu diagrama tiene `id INT PRIMARY KEY`, te
saltaste el análisis y te fuiste al diseño.

**3. Cifras sin origen.**
Un presupuesto donde los números aparecen sin decir de dónde salen no sustenta nada. Cada cifra
lleva su fuente: una cotización, una tarifa publicada, un promedio de la región.

**4. Un spec que nunca cambió.**
Si tu propuesta final es idéntica a tu primera idea, o no analizaste, o no lo contaste. La sección
«qué cambié y por qué» es la que demuestra que hubo análisis de verdad. En el ejemplo del café, una
sola pregunta de la entrevista —¿hay señal en los lotes?— tumbó la solución web entera.

</details>

---

## Qué competencia evidencia cada sección

| Competencia | Qué pide | Secciones |
|---|---|:---:|
| **220501093** · Evaluar requisitos de la solución de software | Analizar y documentar requisitos con metodologías y estándares | 1 · 2 · 3 · 6 |
| **220501094** · Estructurar la propuesta técnica de la solución | Proponer, comparar y costear la solución | 4 · 5 |
| **240201528** · Razonar cuantitativamente | Sustentar con números, ecuaciones y algoritmos | 5 |

---

## Cómo participo

> Hay dos formas y **las dos valen igual para la nota**. La segunda deja, además, un aporte público
> con tu nombre en un repositorio real.

<table>
<tr>
<td width="50%" valign="top">

### 🟢 Sin GitHub

1. Descarga [`plantilla/SPEC.md`](plantilla/SPEC.md) y escríbelo.
2. Súbelo a la actividad que corresponda en Zajuna.
3. Si quieres que se publique aquí con tu nombre, dilo en el comentario de la entrega.

**No necesitas cuenta de GitHub ni saber git.**

</td>
<td width="50%" valign="top">

### 🔵 Con GitHub

1. **Fork** a este repositorio.
2. Crea `proyectos/tu-proyecto/SPEC.md`.
3. Abre un **pull request**.

Todo desde el navegador, sin instalar nada. Quince minutos la primera vez.
→ [**El paso a paso**](CONTRIBUTING.md)

</td>
</tr>
</table>

---

## Qué hay aquí

```
spec-driven-adso/
├── plantilla/SPEC.md                  ← las seis secciones, listas para llenar
├── proyectos/
│   └── recoleccion-cafe/SPEC.md       ← el ejemplo completo. Empieza por aquí
├── docs/                              ← la guía publicada
├── CONTRIBUTING.md                    ← fork y pull request, paso a paso
└── .github/                           ← plantilla de PR y de issues
```

---

## Sobre los datos personales

Este repositorio es público. En cumplimiento de la **Ley 1581 de 2012**, el nombre de un aprendiz
aparece en su spec **solo si lo autorizó de forma expresa**. Quien prefiera no aparecer, su spec se
publica con el nombre del proyecto y sin autoría, o no se publica. Para pedir que se retire un spec,
basta con escribirle al instructor o abrir un *issue*.

Ningún spec de este repositorio contiene documentos de identidad, correos personales, teléfonos ni
calificaciones.

---

<div align="center">

**Mario Alejandro Zarta Arias** — instructor técnico y director de grupo, ficha 3466032
Centro para el Desarrollo Tecnológico de la Construcción y la Industria · Regional Quindío · SENA

<sub>El contenido de los specs es de sus autores. El andamiaje del repositorio se publica bajo <a href="LICENSE">licencia MIT</a>.</sub>

</div>
