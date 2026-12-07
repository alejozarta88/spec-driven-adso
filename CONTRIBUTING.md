# Cómo entrego mi spec

Hay dos caminos. **Los dos valen exactamente igual para la nota.** El segundo te deja, además,
un aporte público con tu nombre en un repositorio real.

Lo que entregas es siempre lo mismo: **un archivo con las seis secciones**. Lo único que cambia
es por dónde lo mandas.

---

## Camino 1 — Sin GitHub

1. Descarga [`plantilla/SPEC.md`](plantilla/SPEC.md) y escríbela. Si prefieres entregar la
   maqueta en PDF en vez del archivo de texto, también vale.
2. **Ponle tu nombre al archivo**, exactamente así:

   ```
   Apellido_Nombre_SPEC.md        (o Apellido_Nombre_Maqueta.pdf)
   Gonzalez_Deissy_SPEC.md
   ```

   Sin tildes y sin espacios. Si llega como `Documento1.pdf` no sé de quién es.
3. Súbelo a la actividad que corresponda en Zajuna, y en **Comentarios de la entrega** escribe
   qué parte la sustenta.
4. Si quieres que se publique aquí con tu nombre, dilo en ese mismo comentario. Si no dices
   nada, no se publica.

> **¿Zajuna no te deja subir?** No te quedes sin entregar. Manda el archivo —o el enlace— a
> **mzarta@sena.edu.co**, con el asunto `GA2 — Apellido Nombre — Ficha 3466032` y, en el
> cuerpo, la lista de actividades que cubre. Esa entrega vale igual y yo la registro en la
> plataforma.

---

## Camino 2 — Con GitHub

La primera vez toma unos quince minutos. Después son dos minutos.

### Los tres nombres

Son lo único que tienes que copiar tal cual. Es lo que me permite encontrar tu trabajo sin
buscarlo, y lo que hace que el repositorio se lea como un repositorio de verdad.

| | Cómo se llama | Ejemplo |
|---|---|---|
| **Tu archivo** | `proyectos/apellido-nombre/SPEC.md` | `proyectos/gonzalez-deissy/SPEC.md` |
| **Tu rama** | `spec/apellido-nombre` | `spec/gonzalez-deissy` |
| **Tu pull request** | `spec: Nombre Apellido — Nombre del proyecto` | `spec: Deissy González — Control de entregas de café` |

Todo en **minúsculas y con guiones**, sin tildes y sin espacios: `jimenez-jean`, no
`Jiménez Jean`. Si trabajan en pareja, usen los dos apellidos: `gonzalez-herrera`.

### Lo que necesitas

Una cuenta de GitHub. Se crea en [github.com/signup](https://github.com/signup) con un correo y
nada más. Usa un nombre de usuario que te sirva para mostrar: lo van a ver en una entrevista.

### Paso a paso, desde el navegador

No tienes que instalar git. Todo esto se hace desde la página.

**1. Haz un fork.**
Arriba a la derecha de este repositorio, botón **Fork** → **Create fork**. Ahora tienes tu
propia copia en `github.com/<tu-usuario>/spec-driven-adso`.

**2. Crea tu carpeta y tu archivo.**
En *tu* copia, entra a `proyectos/` → **Add file** → **Create new file**.
En el nombre del archivo escribe, todo junto:

```
apellido-nombre/SPEC.md
```

La barra `/` crea la carpeta sola.

**3. Pega tu spec.**
Copia el contenido de [`plantilla/SPEC.md`](plantilla/SPEC.md), pégalo y reemplázalo por lo
tuyo.

**4. Guárdalo en una rama.**
Abajo, en **Commit new file**, escoge **Create a new branch for this commit** y escribe el
nombre de la rama:

```
spec/apellido-nombre
```

Luego **Propose new file**.

**5. Abre el pull request.**
Revisa que diga:

```
base: alejozarta88/spec-driven-adso  ←  compare: spec/apellido-nombre
```

Ponle de título `spec: Nombre Apellido — Nombre del proyecto`, llena la plantilla que sale sola
y dale **Create pull request**.

**6. Espera la revisión.**
Voy a leerlo y dejar comentarios en el propio PR. Cuando esté, lo apruebo y queda publicado en
[la página del repositorio](https://alejozarta88.github.io/spec-driven-adso/).

> **Sube también a Zajuna.** El pull request es la vitrina; la nota se registra en la
> plataforma. Un spec que solo está aquí no queda calificado.

---

## Qué reviso en un pull request

Lo mismo que en cualquier otra forma de entrega, ni más ni menos:

- [ ] Las seis secciones están, y ninguna quedó con el texto de la plantilla sin reemplazar.
- [ ] Las historias de usuario tienen criterios de aceptación de verdad, no «que funcione bien».
- [ ] El caso de uso tiene el flujo completo, paso a paso.
- [ ] El modelo de dominio son conceptos del negocio, no tablas de base de datos.
- [ ] Cada cifra del presupuesto dice de dónde sale.
- [ ] La ecuación está resuelta paso a paso y el resultado está interpretado.
- [ ] El algoritmo tiene un ejemplo numérico resuelto.
- [ ] La lista de chequeo está aplicada a tu propio trabajo, y dice qué encontraste.

---

## Reglas de convivencia

- Una carpeta por proyecto, dentro de `proyectos/`. No toques carpetas ajenas.
- Si trabajan en pareja, un solo PR con los dos nombres.
- No subas documentos de identidad, correos, teléfonos ni calificaciones. Ni tuyos ni de nadie.
- Si copias algo, cítalo. Un spec con fuentes citadas vale más que uno que finge que todo es suyo.

¿Algo no te sale? Abre un *issue*, escribe por el grupo de WhatsApp de la ficha o mándame un
correo a **mzarta@sena.edu.co**. Que algo de git no te salga la primera vez es normal y **no
afecta tu nota**.
