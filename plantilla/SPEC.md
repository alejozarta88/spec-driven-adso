# SPEC — <nombre del proyecto>

> Copia este archivo a `proyectos/<nombre-de-tu-proyecto>/SPEC.md` y reemplaza todo lo que esté
> entre `<` y `>`. Borra estas líneas de cita antes de entregar.
>
> Las seis secciones son las mismas seis pantallas de la maqueta. Si ya hiciste la maqueta, esto
> es pasar su contenido a texto, no trabajo nuevo.

| | |
|---|---|
| **Autor** | `<tu nombre, o el nombre del proyecto si prefieres no aparecer>` |
| **Ficha** | 3466032 — Análisis y Desarrollo de Software |
| **Fecha** | `<AAAA-MM-DD>` |
| **Estado** | borrador · en revisión · aprobado |

---

## 1. El problema

`<Qué problema resuelve tu proyecto y de quién es ese problema. Dos o tres párrafos, sin
tecnicismos: como se lo contarías a alguien que no es del área.>`

### Cómo se averiguó  `[ENGLISH]`

> **Esta parte se escribe en inglés, en tiempo pasado.** Cuenta qué hiciste para entender el
> problema: a quién entrevistaste, qué observaste, qué borrador cambiaste, qué ajuste aplicaste.
> *I interviewed three farm owners. I observed the process for two days. I wrote a first draft and
> then I changed the solution, because I found that there was no mobile signal in the fields.*
> Califica la instructora de inglés. El resto de la sección 1 va en español.


`<A quién le preguntaste y qué le preguntaste. Si hiciste una encuesta o una entrevista, pon aquí
la ficha del instrumento: objetivo, técnica, a quién se aplicó y las preguntas.>`

| Campo | Contenido |
|---|---|
| Objetivo del instrumento | `<...>` |
| Técnica | `<encuesta / entrevista / observación>` |
| A quién se aplicó | `<...>` |
| Preguntas | `<...>` |

> Cubre `GA2-220501094-AA1-EV02`

---

## 2. Quién lo usa y qué hace

### Historias de usuario

`<Tres como mínimo. Cada una con sus criterios de aceptación: cómo sabrías que quedó bien hecha.>`

**HU-01 · `<título>`**
Como `<rol>` quiero `<acción>` para `<beneficio>`.

- [ ] `<criterio de aceptación>`
- [ ] `<criterio de aceptación>`

**HU-02 · `<título>`**
Como `<rol>` quiero `<acción>` para `<beneficio>`.

- [ ] `<criterio de aceptación>`

> Cubre `GA2-220501093-AA1-EV03`

### Casos de uso

`<El diagrama. Puedes pegarlo como imagen o dibujarlo en Mermaid, que GitHub renderiza solo.>`

```mermaid
flowchart LR
  actor1((Actor))
  actor1 --> cu1[Caso de uso 1]
  actor1 --> cu2[Caso de uso 2]
```

> Reemplaza los nombres por los tuyos. Dentro de un bloque mermaid no uses los
> signos `<` y `>`: rompen el dibujo.

**CU-01 · `<nombre del caso de uso>`**

| | |
|---|---|
| Actor | `<...>` |
| Precondición | `<...>` |
| Flujo principal | 1. `<...>`<br>2. `<...>`<br>3. `<...>` |
| Postcondición | `<...>` |

> Cubre `GA2-220501093-AA1-EV02`

---

## 3. Cómo funciona por dentro

### Diagrama de actividades

`<El proceso que más te interese, con sus decisiones.>`

```mermaid
flowchart TD
  a[Inicio del proceso] --> b{Decision}
  b -->|si| c[Accion cuando si]
  b -->|no| d[Accion cuando no]
```

`<Debajo, qué hace cada actividad y qué decide cada rombo.>`

> Cubre `GA2-220501093-AA1-EV04`

### Modelo de dominio

`<Las cosas del problema, sus datos y cómo se relacionan. No es el diseño de la base de datos:
son los conceptos del negocio.>`

```mermaid
classDiagram
  class Entidad {
    string atributo
    decimal otroAtributo
  }
  class OtraEntidad {
    date fecha
  }
  Entidad "1" --> "*" OtraEntidad
```

> Cubre `GA2-220501093-AA2-EV01`

---

## 4. El producto

`<Tres pantallas del sistema. Pega las imágenes o enlaza la maqueta navegable.>`

### Ficha técnica

| Campo | Contenido |
|---|---|
| Nombre y versión | `<...>` |
| Módulos | `<...>` |
| Requisitos mínimos | `<...>` |
| Usuarios previstos | `<...>` |

> Cubre `GA2-220501094-AA2-EV01`

---

## 5. Cuánto cuesta y por qué  `[ENGLISH]`

> **Esta sección se escribe completa en inglés, con comparativos y superlativos.** Compara
> tecnología contra tecnología, costo contra costo, alternativa contra alternativa; después
> quédate con la mejor opción, descríbela en superlativo y recomiéndala.
> *Option A is cheaper than option B, but it is slower than the other two. Option C is the fastest
> and the most reliable of the three. It is the best choice for this project, and this is why I
> recommend it.*
> Califica la instructora de inglés.


### Stack elegido y condiciones económicas

`<Qué tecnologías vas a usar y qué implica cada una: licencias, hospedaje, dominio, servicios.>`

> Cubre `GA2-220501094-AA1-EV03`

### Comparación

| Alternativa | Costo | A favor | En contra |
|---|---|---|---|
| `<opción A>` | `<$>` | `<...>` | `<...>` |
| `<opción B>` | `<$>` | `<...>` | `<...>` |

**Elegimos `<opción>` porque `<razón>`.**

> Cubre `GA2-220501094-AA3-EV01`

### Presupuesto

| Concepto | Valor |
|---|---|
| `<...>` | `<$>` |
| **Total** | `<$>` |

`<Y qué cambiaste desde tu primera idea, y por qué.>`

> Cubre `GA2-220501094-AA3-EV02`, `GA2-220501094-AA4-EV01` y `GA2-220501094-AA4-EV02`

### La ecuación

`<Plantea una ecuación con un número de tu presupuesto y resuélvela paso a paso. Después
interpreta el resultado: qué significa para el proyecto.>`

> Cubre `GA2-240201528-AA2-EV01` y `GA2-240201528-AA1-EV01`

### El algoritmo

`<Un algoritmo que calcule un área o un volumen de tu proyecto, con un ejemplo numérico resuelto.>`

```
<pseudocódigo o código>
```

> Cubre `GA2-240201528-AA4-EV01`

---

## 6. Qué se revisó

### Cómo se valida la documentación

`<Un mapa conceptual, o una explicación en prosa, de cómo se valida el análisis: qué se revisa,
con qué criterio y quién lo aprueba.>`

> Cubre `GA2-220501093-AA3-EV01`

### Lista de chequeo aplicada

| Artefacto | Cumple | Observación |
|---|---|---|
| Historias de usuario con criterios | sí / no | `<...>` |
| Casos de uso con flujo completo | sí / no | `<...>` |
| Diagrama de actividades con decisiones | sí / no | `<...>` |
| Modelo de dominio sin entidades sueltas | sí / no | `<...>` |
| Presupuesto con fuente de cada cifra | sí / no | `<...>` |

**Conclusión.** `<Qué quedó bien, qué encontraste al revisar y qué ajustaste.>`

> Cubre `GA2-220501093-AA3-EV02`
