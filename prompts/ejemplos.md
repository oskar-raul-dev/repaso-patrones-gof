# Ejemplos y ejercicios por lenguaje — Patrones GoF

Lee [instrucciones.md](instrucciones.md) y la explicación del patrón. Lenguajes disponibles a petición: **Java, C++, C#, Go, PHP, TypeScript y JavaScript**. Usa directorios `java`, `cpp`, `csharp`, `go`, `php`, `typescript` y `javascript`.

Consulta [crear-estructura-base.md](crear-estructura-base.md) para resolver la carpeta canónica del patrón. Los directorios `ejemplos/<lenguaje>/` pueden existir con `.gitkeep`: son reservas y no ejemplos disponibles. Crea el README, código y estructura idiomática del ejemplo únicamente al solicitarse su desarrollo. `ejercicios.md` va junto al README del patrón; sus diagramas generales se guardan en `img/`.

## Alcance de cada ejemplo

Genera solo los patrones y lenguajes pedidos. Si se solicita un ejemplo sin lenguaje y no hay preferencia vigente, pregunta ese dato; mientras tanto puedes concretar el escenario y los criterios de aceptación. No selecciones los siete por defecto.

Define un problema pequeño con comportamiento observable. Muestra una solución inicial razonable, la necesidad que motiva el cambio, la implementación del patrón y sus consecuencias. Evita introducir deliberadamente código absurdo para justificarlo. Mantén el mismo escenario y contrato al comparar lenguajes, explicando diferencias semánticas.

Incluye código completo, dependencias mínimas, versión o estándar utilizado, punto de entrada, instrucciones de compilación o ejecución, resultado esperado y comprobaciones significativas. Documenta prerrequisitos y limpieza si se crean recursos. Prefiere biblioteca estándar; añade frameworks solo si aportan al objetivo pedido.

## Adaptación idiomática

- Java y C#: explica contratos, composición y ciclo de vida; no confundas un contenedor de inyección con la intención del patrón.
- C++: explicita propiedad, duración y copia; usa RAII y punteros inteligentes cuando corresponda, evitando fugas y comportamiento indefinido.
- Go: utiliza interfaces, composición y funciones; no simules jerarquías de clases.
- PHP: especifica versión, tipos y autoload o dependencias si se usan.
- TypeScript: distingue comprobación estática de comportamiento en ejecución.
- JavaScript: declara entorno y sistema de módulos; aprovecha objetos, funciones y prototipos cuando simplifiquen el diseño.

En Observer, contempla cancelación de suscripciones y vida de los participantes. En Singleton, explica alcance real y riesgos de estado global. En ejemplos con concurrencia, demuestra o limita sus garantías; no añadas concurrencia sin necesidad pedagógica.

## Ejercicios y verificación

Separa el enunciado y criterios de evaluación en `ejercicios.md` de la solución en `ejemplos/<lenguaje>/`. Incluye al menos un cambio de requisito o caso límite que permita evaluar el beneficio y coste del diseño. Añade pruebas cuando verifiquen comportamiento, contratos o ciclo de vida; evita pruebas que solo reproduzcan la estructura de clases.

El README del ejemplo debe cumplir índice, retornos y tabla de seguimiento. Registra comandos ejecutados y resultados observados. Si falta compilador o runtime, declara la ejecución pendiente y ofrece pasos reproducibles; no simules un resultado exitoso. Actualiza solo el lenguaje y entregables realmente creados.

## Activación breve

> Usa `ejemplos.md` y `instrucciones.md` para crear un ejemplo de [patrón] en [lenguaje(s)] sobre [escenario]. Incluye ejecución, comportamiento esperado, una variación del requisito y comprobaciones pertinentes. [Incluye/no incluyas] un enunciado separado.
