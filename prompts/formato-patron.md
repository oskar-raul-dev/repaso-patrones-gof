# Formato de explicación de un patrón GoF

Lee [instrucciones.md](instrucciones.md). Redacta el README del patrón solicitado; no generes automáticamente ejercicios, implementaciones ni entrevistas.

Resuelve el ID y la ruta `<familia>/<NN-patron>/README.md` mediante [crear-estructura-base.md](crear-estructura-base.md). El README inicial puede estar vacío: al redactarlo incorpora toda la navegación y el seguimiento. Conserva `ejemplos/` para implementaciones e `img/` para diagramas y fuentes.

## Estructura de la explicación

Usa un H1 con nombre español y canónico inglés, familia e ID estable. Añade `## Índice` y desarrolla estas secciones, ajustando profundidad al problema:

1. Intención y resumen: qué decisión de diseño permite expresar.
2. Problema y contexto: escenario concreto y fuerzas que lo hacen relevante.
3. Solución directa y señales de cambio: cómo resolverlo antes de introducir el patrón y cuándo empieza a resultar insuficiente.
4. Estructura y participantes: responsabilidades y diagrama de clases o componentes cuando ayude.
5. Colaboración: flujo de una operación y diagrama de secuencia si añade información.
6. Variantes y diferencias entre lenguajes: qué es esencial y qué es detalle de implementación.
7. Cuándo usarlo y cuándo evitarlo: criterios observables, supuestos y caso donde basta una alternativa más simple.
8. Consecuencias: ventajas, costes, complejidad, extensibilidad, pruebas y riesgos pertinentes.
9. Mal uso y refactorización: señales, causa, efecto y corrección; enlaza antipatrones existentes.
10. Comparación con patrones relacionados: diferencia de intención y criterio de elección, además de posibles combinaciones.
11. Práctica e entrevistas: enlaza solo entregables existentes y enumera los pendientes como tales.
12. Seguimiento: tabla independiente para teoría, cada ejemplo solicitado, preguntas y respuestas, con evidencia y estado de borrador.
13. Referencias: fuentes consultadas y lecturas recomendadas diferenciadas.

Los números anteriores ordenan la plantilla; usa encabezados descriptivos y mantén los enlaces de retorno exigidos para README. Evita subsecciones vacías y afirmaciones de seguridad, rendimiento o concurrencia sin supuestos. Los fragmentos mínimos pueden ilustrar el mecanismo; el proyecto ejecutable vive en `ejemplos/<lenguaje>/`.

## Comparaciones pertinentes

Incluye las que correspondan al patrón: Factory Method frente a Abstract Factory y fábrica simple; Builder frente a constructor o parámetros con nombre; Adapter frente a Facade, Decorator y Proxy; Bridge frente a Adapter; Strategy frente a State y Template Method; Observer local frente a publicación/suscripción distribuida. No presentes una fábrica simple como uno de los 23 patrones GoF.

## Activación breve

> Explica [patrón] siguiendo `formato-patron.md` y `instrucciones.md`. Prioriza problema, colaboración, consecuencias, alternativas y mal uso. Crea únicamente la explicación teórica y actualiza su seguimiento.
