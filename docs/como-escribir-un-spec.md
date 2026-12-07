# Qué es un spec y por qué no es un informe

Un informe cuenta lo que alguien hizo. Un spec le sirve a quien va a construir el sistema.

La diferencia está en el destinatario. El informe se escribe para que lo califiquen: mira todo lo
que trabajé. El spec se escribe para que otra persona —o un agente de IA— pueda tomarlo y construir
el producto sin preguntarte nada. **Si tu spec deja dudas, el spec está incompleto.** Esa es toda la
prueba, y es mucho más exigente que un informe.

## La prueba del desconocido

Dale tu spec a alguien que no sabe nada de tu proyecto y pregúntale:

- ¿Qué problema resuelve y de quién es ese problema?
- ¿Quién lo usa y qué puede hacer cada uno?
- ¿Qué entidades maneja por dentro y cómo se relacionan?
- ¿Con qué se construye, cuánto cuesta y por qué esa opción?

Si tiene que preguntarte algo para responder, ahí está lo que falta.

## Los cuatro errores que más se repiten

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
sola pregunta de la entrevista —¿hay señal en los lotes?— tumbó la solución web entera. Eso es lo
que hay que mostrar.

## Lo que lo hace bueno

Un buen spec se reconoce rápido: cada decisión dice **por qué**, y cada decisión se remite a algo
que alguien dijo en el levantamiento. Lo que no tenga origen en el problema real, sobra.

Mira el [ejemplo completo](https://github.com/alejozarta88/spec-driven-adso/blob/main/proyectos/recoleccion-cafe/SPEC.md)
y fíjate en las frases que empiezan por «por qué quedó así» y «qué se dejó por fuera». Esas son las
que valen.
