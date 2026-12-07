# Cómo aportar tu spec

Hay dos caminos. **Los dos valen exactamente igual para la nota.** El segundo te deja, además, un
pull request con tu nombre en un repositorio público.

---

## Camino 1 — Sin GitHub

1. Descarga [`plantilla/SPEC.md`](plantilla/SPEC.md) y escríbelo.
2. Súbelo a la actividad que corresponda en Zajuna.
3. Si quieres que se publique aquí con tu nombre, dilo en el comentario de la entrega. Si no dices
   nada, no se publica.

Listo. No necesitas nada más.

---

## Camino 2 — Con GitHub

La primera vez toma unos quince minutos. Después son dos minutos.

### Lo que necesitas

Una cuenta de GitHub. Se crea en [github.com/signup](https://github.com/signup) con un correo y
nada más. Usa un nombre de usuario que te sirva para mostrar: lo van a ver en una entrevista.

### Paso a paso, desde el navegador

No tienes que instalar git. Todo esto se hace desde la página.

**1. Haz un fork.**
Arriba a la derecha de este repositorio, botón **Fork** → **Create fork**. Ahora tienes tu propia
copia en `github.com/<tu-usuario>/spec-driven-adso`.

**2. Crea tu carpeta y tu archivo.**
En *tu* copia, entra a `proyectos/` → **Add file** → **Create new file**.
En el nombre del archivo escribe, todo junto:

```
nombre-de-tu-proyecto/SPEC.md
```

La barra `/` crea la carpeta sola. Usa minúsculas y guiones: `recoleccion-cafe`, no
`Recolección Café`.

**3. Pega tu spec.**
Copia el contenido de [`plantilla/SPEC.md`](plantilla/SPEC.md), pégalo y reemplaza lo tuyo.
Abajo, en **Commit new file**, escribe un mensaje corto: `agrega spec de <tu proyecto>`.

**4. Abre el pull request.**
Vuelve a la portada de tu copia. Aparece una franja amarilla con **Compare & pull request** —
dale. Si no aparece: pestaña **Pull requests** → **New pull request**.

Revisa que diga:

```
base: alejozarta88/spec-driven-adso  ←  compare: <tu-usuario>/spec-driven-adso
```

Llena la plantilla que sale sola y dale **Create pull request**.

**5. Espera la revisión.**
Voy a leerlo y dejar comentarios en el propio PR. Cuando esté, lo apruebo y queda publicado en
[la página del repositorio](https://alejozarta88.github.io/spec-driven-adso/).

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

¿Algo no te sale? Abre un *issue* o escribe por el grupo de WhatsApp de la ficha. Que algo de git
no te salga la primera vez es normal y no afecta tu nota.
