# Antipatrones y mal uso de patrones GoF

Lee [instrucciones.md](instrucciones.md) y el contenido del patrón relacionado. Desarrolla únicamente el caso o sección solicitado bajo `04-antipatrones/`, con referencias cruzadas a las explicaciones existentes.

La navegación y el seguimiento del bloque están en `04-antipatrones/README.md`. Usa [crear-estructura-base.md](crear-estructura-base.md) para las rutas e IDs de patrones relacionados. No generes subcapítulos de antipatrones al crear la estructura base: conserva «Pendiente de definir» hasta acordar su desglose.

Para acordar temas y registrarlos en el README, usa [discutir-antipatrones.md](discutir-antipatrones.md). Para desarrollar un capítulo acordado, usa [redactar-antipatrones.md](redactar-antipatrones.md) junto con esta guía temática.

## Enfoque

Distingue un antipatrón reconocido, un olor de diseño y un uso inadecuado de un patrón. No inventes nombres como si pertenecieran a un catálogo canónico ni declares que un patrón es siempre un antipatrón. Si empleas una etiqueta didáctica propia, indícalo.

Posibles temas para discutir o desarrollar a petición:

- Introducir patrones por anticipación sin variación real: abstracciones y fábricas innecesarias.
- Singleton como estado global mutable: dependencias ocultas, aislamiento de pruebas y concurrencia.
- Herencia rígida, jerarquías profundas y abuso de Template Method frente a composición.
- Observer con suscripciones sin liberar, reentrancia y orden de notificación implícito.
- Decorator o Chain of Responsibility con orden y efectos laterales difíciles de rastrear.
- Strategy o State que solo trasladan condicionales sin clarificar responsabilidades o transiciones.
- Confundir Factory Method con cualquier función que construye objetos.
- Aplicar Visitor a una estructura que cambia constantemente sin evaluar su coste.
- Reproducir estructuras de otro lenguaje ignorando funciones, módulos y mecanismos idiomáticos.

## Estructura del análisis

Para cada caso explica contexto, síntomas observables, decisión que lo origina, consecuencias y cómo distinguirlo de un uso legítimo. Incluye un ejemplo mínimo antes y después, alternativas y pasos de refactorización que preserven comportamiento. Muestra cuándo mantener la solución actual es razonable.

La corrección debe responder a un problema demostrable; no prescribas cambiar de patrón por estética. Si atribuyes mejoras de rendimiento, verifica mediante mediciones contextualizadas o limita la afirmación a una hipótesis. Las implementaciones completas se generan solo con el alcance y lenguaje pedidos mediante [ejemplos.md](ejemplos.md).

## Activación breve

> Usa `antipatrones.md` y `instrucciones.md` para analizar [mal uso o antipatrón]. Explica señales, contexto donde sí sería válido, consecuencias y refactorización mínima con comportamiento preservado. Lenguaje del ejemplo mínimo: [lenguaje, si aplica].
