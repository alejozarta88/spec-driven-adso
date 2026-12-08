<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/banner-dark.svg">
  <img src=".github/banner.svg" alt="spec-driven-adso — Primero el spec, después el código" width="100%">
</picture>

<br>

Un spec define qué hace un sistema, para quién, cómo está construido por dentro y cuánto cuesta
— **antes** de escribir código.
Así se especifica el software en la industria, y así vamos a trabajar aquí.

### [▶&nbsp; Empieza leyendo un spec completo](proyectos/recoleccion-cafe/SPEC.md)

[Escribir el mío](plantilla/SPEC.md) &nbsp;·&nbsp; [Cómo lo entrego](CONTRIBUTING.md) &nbsp;·&nbsp; [Ver los publicados](https://alejozarta88.github.io/spec-driven-adso/)

</div>

<br>

## Las seis secciones

Siempre en el mismo orden. Son las mismas seis pantallas de la maqueta: si ya la hiciste, esto es
pasar su contenido a texto, no trabajo nuevo.

| | Sección | Qué va aquí | Evidencias que resuelve |
|:--:|---|---|:--:|
| **1** | **El problema** | Qué resuelve, de quién es el problema y cómo lo averiguaste | 1 |
| **2** | **Quién lo usa y qué hace** | Historias de usuario con criterios, y el diagrama de casos de uso | 2 |
| **3** | **Cómo funciona por dentro** | Diagrama de actividades y modelo de dominio | 2 |
| **4** | **El producto** | Tres pantallas navegables y la ficha técnica | 1 |
| **5** | **Cuánto cuesta y por qué** | Stack, tabla comparativa, presupuesto, la ecuación y el algoritmo | 7 |
| **6** | **Qué revisé** | La lista de chequeo aplicada a tu propio trabajo, y qué ajustaste | 2 |

> **Dos partes van en inglés.** Para la ficha 3466032, «cómo se averiguó» de la sección 1 se
> escribe en inglés y en pasado, y la sección 5 completa se escribe en inglés con comparativos y
> superlativos. Señálalas con `[ENGLISH]`. El resto del spec va en español. Así concertado con la
> instructora de inglés el 7 de diciembre de 2026.

<br>

## Por qué un spec y no un informe

Un informe cuenta lo que alguien hizo. Un spec le sirve a quien va a construir el sistema.

La diferencia no es de formato: es de destinatario. El informe se escribe para que lo califiquen.
El spec se escribe para que otra persona —o un agente de IA— pueda tomarlo y construir el producto
sin tener que preguntarte nada. **Si tu spec deja dudas, el spec está incompleto**, y eso se nota
al leerlo.

<details>
<summary><b>&nbsp;Los cuatro errores que más se repiten</b></summary>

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

<br>

## Qué competencia evidencia cada sección

| Competencia | Qué pide | Secciones |
|---|---|:--:|
| **220501093** · Evaluar requisitos de la solución de software | Analizar y documentar requisitos con metodologías y estándares | 1 · 2 · 3 · 6 |
| **220501094** · Estructurar la propuesta técnica de la solución | Proponer, comparar y costear la solución | 4 · 5 |
| **240201528** · Razonar cuantitativamente | Sustentar con números, ecuaciones y algoritmos | 5 |

<br>

## Cómo lo entrego

Dos formas, y **las dos valen igual para la nota**. La segunda deja, además, un aporte público con
tu nombre en un repositorio real.

<table>
<tr>
<th width="50%" align="left">Sin GitHub</th>
<th width="50%" align="left">Con GitHub</th>
</tr>
<tr>
<td valign="top">

1. Descarga [la plantilla](plantilla/SPEC.md) y escríbela.
2. Nómbrala `Apellido_Nombre_SPEC.md`.
3. Súbela a la actividad que corresponda en Zajuna.
4. Si quieres que se publique aquí con tu nombre, dilo en el comentario de la entrega.

**No necesitas cuenta de GitHub ni saber git.**
Si Zajuna no te deja subir, mándala a `mzarta@sena.edu.co`.

</td>
<td valign="top">

1. **Fork** a este repositorio.
2. Crea `proyectos/apellido-nombre/SPEC.md`.
3. Guárdalo en la rama `spec/apellido-nombre`.
4. Abre un **pull request** titulado `spec: Nombre Apellido — Proyecto`.

Todo desde el navegador, sin instalar nada. Quince minutos la primera vez.
→ [**El paso a paso**](CONTRIBUTING.md)

</td>
</tr>
</table>

<br>

**En los dos casos, sube tu trabajo a Zajuna**: la nota se registra allá. Este repositorio es la
vitrina pública, no el libro de calificaciones.

<br>

## Qué hay en este repositorio

```
spec-driven-adso/
├── plantilla/SPEC.md                  ← las seis secciones, listas para llenar
├── proyectos/
│   └── recoleccion-cafe/SPEC.md       ← el ejemplo completo. Empieza por aquí
├── docs/                              ← la guía publicada
├── CONTRIBUTING.md                    ← fork y pull request, paso a paso
└── .github/                           ← plantillas de pull request y de issues
```

<br>

## Sobre los datos personales

Este repositorio es público. En cumplimiento de la **Ley 1581 de 2012**, el nombre de un aprendiz
aparece en su spec **solo si lo autorizó de forma expresa**. Quien prefiera no aparecer, su spec se
publica con el nombre del proyecto y sin autoría, o no se publica. Para pedir que se retire un spec,
basta con escribirle al instructor o abrir un *issue*.

Ningún spec de este repositorio contiene documentos de identidad, correos personales, teléfonos ni
calificaciones.

<br>

---

<div align="center">

**Mario Alejandro Zarta Arias** — instructor técnico y director de grupo, ficha 3466032

<sub>Centro para el Desarrollo Tecnológico de la Construcción y la Industria · Regional Quindío · SENA<br>
El contenido de los specs es de sus autores. El andamiaje se publica bajo <a href="LICENSE">licencia MIT</a>.</sub>

</div>
