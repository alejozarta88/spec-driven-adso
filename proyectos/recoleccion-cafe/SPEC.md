# SPEC — Registro de recolección de café

| | |
|---|---|
| **Autor** | Ejemplo del instructor |
| **Ficha** | 3466032 — Análisis y Desarrollo de Software |
| **Fecha** | 2026-12-07 |
| **Estado** | aprobado · sirve como referencia |

> Este es el spec de ejemplo. No es de un aprendiz: lo escribí para que vieran qué nivel de
> detalle se espera en cada sección. Cópienle la estructura, no el contenido.

---

## 1. El problema

En las fincas cafeteras del Quindío la recolección se paga por kilo entregado. Durante la cosecha,
un recolector entrega café varias veces al día y el administrador anota cada entrega en un cuaderno:
nombre, lote, kilos, hora. Al final de la semana suma a mano y liquida el pago.

Ese cuaderno falla de tres maneras. Se moja. Se pierden hojas. Y cuando un recolector reclama que
le faltó una entrega, no hay cómo verificar: la única versión de los hechos es la letra del
administrador. En la finca donde levanté la información, de 40 hectáreas y unos 25 recolectores en
pico de cosecha, el administrador calcula que discute dos o tres liquidaciones por semana.

El sistema debe registrar cada entrega en el momento en que ocurre, calcular la liquidación sola y
dejarle a cada recolector una forma de ver sus propias entregas sin tener que pedirle el cuaderno a
nadie.

### Cómo se averiguó

| Campo | Contenido |
|---|---|
| Objetivo del instrumento | Entender cómo se registra y se liquida hoy la recolección, y dónde se pierde información |
| Técnica | Entrevista semiestructurada |
| A quién se aplicó | Un administrador de finca y tres recolectores, en una finca de 40 ha en Circasia, Quindío |
| Preguntas | 1. ¿Cómo anota hoy una entrega y qué datos escribe? 2. ¿Cuántas veces al día entrega un recolector? 3. ¿Qué pasa cuando alguien reclama una entrega que no quedó anotada? 4. ¿Cómo calcula la liquidación de la semana? 5. ¿Qué parte del proceso le quita más tiempo? 6. ¿Qué señal de celular hay en los lotes? |

El hallazgo que cambió el diseño fue la última pregunta: **en los lotes no hay señal**. Eso obliga
a que la aplicación funcione sin conexión y sincronice al volver a la casa de la finca, lo que
descartó de entrada una solución web pura.

> Cubre `GA2-220501094-AA1-EV02`

---

## 2. Quién lo usa y qué hace

### Historias de usuario

**HU-01 · Registrar una entrega en el lote**
Como administrador quiero registrar la entrega de un recolector estando en el lote, sin señal, para
que el dato quede capturado en el momento y no dependa de mi memoria.

- [ ] Puedo registrar una entrega con el celular en modo avión.
- [ ] La entrega guarda recolector, lote, kilos y la hora en que se registró.
- [ ] Si repito por error la misma entrega en menos de un minuto, el sistema me avisa antes de guardar.
- [ ] Al recuperar conexión, las entregas pendientes suben solas y me muestra cuántas subieron.

**HU-02 · Consultar mis entregas**
Como recolector quiero ver mis entregas de la semana para saber cuánto llevo ganado antes de que me
liquiden.

- [ ] Veo la lista de mis entregas con fecha, lote y kilos.
- [ ] Veo el total de kilos y el valor acumulado de la semana en curso.
- [ ] Solo veo las mías: no puedo ver las de otro recolector.

**HU-03 · Liquidar la semana**
Como administrador quiero generar la liquidación de la semana para pagar sin volver a sumar a mano.

- [ ] La liquidación toma todas las entregas de la semana cerrada y las agrupa por recolector.
- [ ] Muestra kilos totales, tarifa aplicada y valor a pagar por persona.
- [ ] Una vez cerrada, la liquidación no se puede modificar; solo anular dejando constancia.

> Cubre `GA2-220501093-AA1-EV03`

### Casos de uso

```mermaid
flowchart LR
  adm((Administrador))
  rec((Recolector))
  adm --> cu1[Registrar entrega]
  adm --> cu2[Cerrar jornada]
  adm --> cu3[Liquidar semana]
  rec --> cu4[Consultar mis entregas]
  cu3 -.incluye.-> cu2
```

**CU-01 · Registrar entrega**

| | |
|---|---|
| Actor | Administrador |
| Precondición | La jornada del día está abierta y el recolector está registrado en la finca |
| Flujo principal | 1. El administrador elige el recolector de la lista.<br>2. Elige el lote donde se recogió.<br>3. Digita los kilos pesados.<br>4. El sistema valida que los kilos estén entre 1 y 200 y que no haya otra entrega idéntica en el último minuto.<br>5. El sistema guarda la entrega en el dispositivo con la hora local y la marca como pendiente de sincronizar.<br>6. El sistema confirma en pantalla y muestra el acumulado del día de ese recolector. |
| Flujo alterno 4a | Si los kilos están fuera del rango, el sistema lo advierte y pide confirmación explícita antes de guardar. |
| Flujo alterno 5a | Si hay conexión, la entrega sube de inmediato y se marca como sincronizada. |
| Postcondición | Existe una entrega asociada al recolector, al lote y a la jornada, con su estado de sincronización |

**CU-03 · Liquidar semana**

| | |
|---|---|
| Actor | Administrador |
| Precondición | Todas las jornadas de la semana están cerradas y no hay entregas pendientes de sincronizar |
| Flujo principal | 1. El administrador elige la semana.<br>2. El sistema verifica que no queden entregas sin sincronizar.<br>3. Agrupa las entregas por recolector y suma los kilos.<br>4. Aplica la tarifa vigente de la semana.<br>5. Genera la liquidación y la deja en estado cerrada. |
| Flujo alterno 2a | Si hay entregas pendientes, el sistema bloquea la liquidación y lista cuáles faltan. |
| Postcondición | Existe una liquidación cerrada e inmutable por cada recolector con entregas en la semana |

> Cubre `GA2-220501093-AA1-EV02`

---

## 3. Cómo funciona por dentro

### Diagrama de actividades — registrar una entrega

```mermaid
flowchart TD
  a[Seleccionar recolector y lote] --> b[Digitar kilos]
  b --> c{¿Kilos entre 1 y 200?}
  c -->|no| d[Advertir y pedir confirmación]
  d --> e{¿Confirma?}
  e -->|no| b
  e -->|sí| f
  c -->|sí| f{¿Entrega duplicada en el último minuto?}
  f -->|sí| g[Avisar y pedir confirmación]
  g --> h
  f -->|no| h[Guardar en el dispositivo]
  h --> i{¿Hay conexión?}
  i -->|sí| j[Sincronizar y marcar subida]
  i -->|no| k[Marcar pendiente]
  j --> l[Mostrar acumulado del día]
  k --> l
```

**Qué hace cada actividad.** *Digitar kilos* recibe el peso de la báscula, que el administrador lee
en el lote. *Guardar en el dispositivo* escribe siempre en la base local primero: ese es el punto
del diseño, porque la conexión no se puede asumir. *Sincronizar* intenta subir y, si falla, no
borra nada: la entrega queda pendiente y se reintenta.

**Qué decide cada rombo.** El primero protege contra el error de digitación —un 1500 en vez de un
150—, pero no lo impide, porque una entrega excepcional puede ser legítima. El segundo evita el
doble registro por toque repetido. El tercero decide entre el camino en línea y el camino sin
conexión, y es el único que no depende del usuario.

> Cubre `GA2-220501093-AA1-EV04`

### Modelo de dominio

```mermaid
classDiagram
  class Finca {
    string nombre
    string municipio
    decimal hectareas
  }
  class Lote {
    string nombre
    decimal areaHectareas
    string variedad
  }
  class Recolector {
    string nombre
    date fechaIngreso
    bool activo
  }
  class Jornada {
    date fecha
    string estado
  }
  class Entrega {
    decimal kilos
    datetime registradaEn
    string estadoSincronizacion
  }
  class Tarifa {
    decimal valorPorKilo
    date vigenteDesde
  }
  class Liquidacion {
    date semanaInicio
    decimal kilosTotales
    decimal valorPagar
    string estado
  }
  Finca "1" --> "*" Lote
  Finca "1" --> "*" Recolector
  Finca "1" --> "*" Jornada
  Jornada "1" --> "*" Entrega
  Recolector "1" --> "*" Entrega
  Lote "1" --> "*" Entrega
  Recolector "1" --> "*" Liquidacion
  Tarifa "1" --> "*" Liquidacion
```

**Por qué quedó así.** *Jornada* existe como entidad propia, y no como una simple fecha dentro de
*Entrega*, porque el negocio necesita cerrarla: mientras está abierta se puede corregir, cerrada no.
*Tarifa* es una entidad con vigencia y no un número dentro de *Liquidación*, porque la tarifa cambia
durante la cosecha y una liquidación vieja debe seguir mostrando la tarifa que se le aplicó. Y
*Entrega* apunta a *Lote* además de a *Jornada* porque la finca quiere saber qué lote está rindiendo
más, que fue una necesidad que apareció en la entrevista sin que yo la preguntara.

**Qué se dejó por fuera.** No hay entidad *Usuario* ni *Rol*: con dos perfiles fijos basta, y
agregarlos ahora sería diseñar para un problema que todavía no existe.

> Cubre `GA2-220501093-AA2-EV01`

---

## 4. El producto

Tres pantallas, enlazadas en la maqueta navegable:
**[ver maqueta](#)** *(reemplaza este enlace por el de tu maqueta)*

1. **Registrar entrega** — recolector, lote, kilos y un botón grande. Pensada para usarse de pie,
   con una mano, bajo el sol. Indicador de sincronización arriba a la derecha.
2. **Mis entregas** — la vista del recolector: lista de la semana, total de kilos y valor acumulado.
3. **Liquidación de la semana** — tabla por recolector con kilos, tarifa y valor, y el botón de
   cerrar semana.

### Ficha técnica

| Campo | Contenido |
|---|---|
| Nombre y versión | Recolecta 1.0 |
| Módulos | Registro de entregas · Consulta del recolector · Liquidación semanal · Sincronización |
| Requisitos mínimos | Android 8 o superior, 2 GB de RAM, 100 MB libres. Funciona sin conexión |
| Usuarios previstos | 1 administrador y hasta 40 recolectores por finca |

> Cubre `GA2-220501094-AA2-EV01`

---

## 5. Cuánto cuesta y por qué

### Stack elegido y condiciones económicas

Aplicación móvil en **Flutter**, base local **SQLite** y backend **Supabase** en su plan gratuito.

Flutter porque una sola base de código sirve para Android y, si algún día hace falta, para iOS.
SQLite porque la aplicación tiene que escribir sin conexión y es la opción estándar en el
dispositivo. Supabase porque su plan gratuito cubre de sobra el volumen de una finca —unas 1.500
entregas por cosecha— y porque la sincronización ya viene resuelta, que es la parte difícil.

Licencias: Flutter y SQLite son gratuitos y de código abierto. Supabase cobra solo al pasar de
500 MB de base de datos, que a este volumen no se alcanza. El único costo recurrente real es la
cuenta de desarrollador de Google Play.

> Cubre `GA2-220501094-AA1-EV03`

### Comparación

| Alternativa | Costo año 1 | A favor | En contra |
|---|---|---|---|
| **Flutter + Supabase** | $ 112.000 | Funciona sin conexión; una sola base de código; sin costo de servidor | Hay que aprender Dart |
| Web en PHP + MySQL con hosting compartido | $ 420.000 | Lenguaje conocido; despliegue sencillo | **No funciona sin conexión**: inservible en el lote |
| App nativa Android + Firebase | $ 112.000 | Rendimiento nativo | Amarrada a Android; Firebase cobra por lectura y eso escala mal |

**Elegimos Flutter + Supabase porque el requisito de trabajar sin señal elimina la opción web, y
entre las dos que quedan, Flutter no amarra el producto a una sola plataforma.**

> Cubre `GA2-220501094-AA3-EV01`

### Presupuesto

| Concepto | Valor | De dónde sale |
|---|---|---|
| Cuenta de desarrollador Google Play (pago único) | $ 103.000 | USD 25 a $4.120 |
| Dominio `.com` para la página del producto | $ 9.000/año | Promedio del mercado local |
| Supabase plan gratuito | $ 0 | Hasta 500 MB; el proyecto usa ~12 MB por cosecha |
| Desarrollo (160 h × $ 18.000) | $ 2.880.000 | Tarifa de practicante ADSO en la región |
| **Total año 1** | **$ 2.992.000** | |

**Qué cambié desde la primera idea.** Arranqué proponiendo una aplicación web, que era más rápida
de construir y más barata. La entrevista la tumbó: sin señal en los lotes, una web no sirve. Cambiar
a Flutter subió el costo de desarrollo unas 40 horas y me obligó a meter SQLite y una cola de
sincronización que no estaban en el alcance inicial. Es más caro y es la única opción que resuelve
el problema real.

> Cubre `GA2-220501094-AA3-EV02`, `GA2-220501094-AA4-EV01` y `GA2-220501094-AA4-EV02`

### La ecuación

**Pregunta.** Si la finca paga $800 por kilo y un recolector quiere ganarse $1.200.000 en la
cosecha, ¿cuántos kilos tiene que entregar, y cuántos kilos diarios son si la cosecha dura 45 días?

Sea `k` los kilos totales:

```
800 · k = 1.200.000
        k = 1.200.000 / 800
        k = 1.500 kilos
```

Y los kilos por día, con `d = 45`:

```
kilos_dia = 1.500 / 45 = 33,3 kilos por día
```

**Interpretación.** Un recolector promedio entrega entre 40 y 60 kilos diarios en plena cosecha, así
que la meta es alcanzable con holgura. El dato sirve para el producto: la pantalla *Mis entregas*
muestra el acumulado precisamente para que el recolector pueda hacer esta cuenta sin pedirle nada a
nadie, que era el problema de partida.

> Cubre `GA2-240201528-AA2-EV01` y `GA2-240201528-AA1-EV01`

### El algoritmo

La finca necesita dos cálculos: el **área** de un lote, para estimar cuánto debería rendir, y el
**volumen** de la tolva donde se acopia el café, para saber cuándo hay que vaciarla.

```
ALGORITMO calcular_capacidad_lote

ENTRADAS
  largo_m, ancho_m        : dimensiones del lote en metros
  arboles_por_ha          : densidad de siembra
  kg_por_arbol            : rendimiento esperado por árbol
  tolva_largo_m, tolva_ancho_m, tolva_alto_m : dimensiones de la tolva
  densidad_cafe_kg_m3     : densidad del café en cereza

INICIO
  area_m2        <- largo_m * ancho_m
  area_ha        <- area_m2 / 10000
  arboles        <- area_ha * arboles_por_ha
  produccion_kg  <- arboles * kg_por_arbol

  volumen_m3     <- tolva_largo_m * tolva_ancho_m * tolva_alto_m
  capacidad_kg   <- volumen_m3 * densidad_cafe_kg_m3
  vaciados       <- TECHO(produccion_kg / capacidad_kg)

  RETORNAR area_ha, produccion_kg, capacidad_kg, vaciados
FIN
```

**Ejemplo resuelto.** Lote de 120 m × 85 m, 5.000 árboles por hectárea, 2,5 kg por árbol. Tolva de
2 m × 1,5 m × 1,2 m. Densidad del café en cereza: 650 kg/m³.

```
area_m2       = 120 × 85            = 10.200 m²
area_ha       = 10.200 / 10.000     = 1,02 ha
arboles       = 1,02 × 5.000        = 5.100 árboles
produccion_kg = 5.100 × 2,5         = 12.750 kg

volumen_m3    = 2 × 1,5 × 1,2       = 3,6 m³
capacidad_kg  = 3,6 × 650           = 2.340 kg
vaciados      = TECHO(12.750/2.340) = TECHO(5,45) = 6 vaciados
```

El lote produce 12.750 kg en la cosecha y la tolva hay que vaciarla seis veces. Ese número es el que
le permite al administrador programar los viajes al beneficiadero.

> Cubre `GA2-240201528-AA4-EV01`

---

## 6. Qué se revisó

### Cómo se valida la documentación

La validación de este spec sigue cuatro criterios, en este orden:

1. **Trazabilidad.** Cada elemento del diseño se remite a algo dicho en la entrevista. Lo que no
   tenga origen en el levantamiento, sobra.
2. **Completitud.** Cada historia tiene criterios verificables y cada caso de uso tiene flujo
   principal y al menos un alterno.
3. **Consistencia.** Las entidades del modelo de dominio aparecen en los casos de uso, y al revés.
4. **Sustento numérico.** Cada cifra del presupuesto dice de dónde sale.

Aprueba el instructor técnico, que es quien recibe la evidencia. En un equipo real aprobaría el
líder técnico junto con el cliente.

> Cubre `GA2-220501093-AA3-EV01`

### Lista de chequeo aplicada

| Artefacto | Cumple | Observación |
|---|---|---|
| Historias de usuario con criterios verificables | sí | Las tres tienen criterios medibles. HU-02 ganó el criterio de privacidad al revisarla |
| Casos de uso con flujo completo | sí | CU-01 y CU-03 documentados con flujos alternos. CU-02 y CU-04 quedaron solo enunciados |
| Diagrama de actividades con decisiones | sí | Tres decisiones, todas con su explicación |
| Modelo de dominio sin entidades sueltas | sí | Las siete entidades aparecen en algún caso de uso |
| Presupuesto con fuente de cada cifra | sí | Se agregó la columna «de dónde sale» al revisar |
| Trazabilidad con el levantamiento | **parcial** | La densidad de siembra y el rendimiento por árbol son promedios de la región, no datos de la finca |

**Conclusión.** El spec quedó consistente y el hallazgo de la falta de señal se ve reflejado en todo
el diseño, que era lo importante. Al aplicar la lista encontré dos cosas: el presupuesto no decía de
dónde salía cada cifra —lo corregí agregando una columna— y HU-02 no decía que un recolector no
puede ver las entregas de otro, que es un requisito de privacidad que estaba implícito y ahora es
explícito.

Queda un pendiente honesto: dos de los números del algoritmo son promedios regionales y no datos
medidos en la finca. Antes de construir habría que confirmarlos con el administrador, y así quedó
anotado.

> Cubre `GA2-220501093-AA3-EV02`
