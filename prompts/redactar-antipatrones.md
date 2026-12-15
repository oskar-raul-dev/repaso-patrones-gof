# Redacción de un capítulo — Antipatrones

Lee [instrucciones.md](instrucciones.md), [redactar.md](redactar.md), [antipatrones.md](antipatrones.md) y `04-antipatrones/README.md`. Identifica ID, título, alcance confirmado y ruta del capítulo solicitado. Usa [discutir-antipatrones.md](discutir-antipatrones.md) como referencia del proceso de acuerdos, sin reactivar una discusión ya cerrada.

## Alcance y entrada

Desarrolla únicamente el capítulo o apartado pedido. Conserva su número, decisiones y exclusiones. No elijas unilateralmente el siguiente tema ni redactes todo el bloque.

Si el README ya registra el acuerdo, procede sin pedir aprobarlo otra vez. Una instrucción explícita del usuario puede definir o modificar el alcance en la misma sesión: regístrala y trabaja sobre ella. Si falta una decisión material y la solicitud no la resuelve, pregunta por ella y avanza solo con lo independiente. No inventes acuerdos ni conviertas candidatos de la guía en capítulos aprobados.

El destino es `04-antipatrones/NN-tema.md` según el README. No renumeres para insertar un tema. Si se revisa contenido existente, conserva las partes válidas y distingue corrección de ampliación.

## Estructura del capítulo

Usa Markdown UTF-8, un H1 con el título acordado, `## Índice` con enlaces a sus secciones y subsecciones, y retornos al índice al final de cada una. Incluye navegación al README del bloque. Respeta el esquema confirmado; esta plantilla orienta el contenido y no exige apartados vacíos ni cuotas de extensión:

1. Identificación y clasificación: antipatrón reconocido, olor de diseño o mal uso; indica si el nombre es una etiqueta didáctica.
2. Contexto y problema: fuerzas, restricciones y decisión que lleva al diseño problemático.
3. Síntomas observables: cómo reconocerlo y distinguirlo de una preferencia estética.
4. Consecuencias: dependencias, complejidad, pruebas, ciclo de vida u otros efectos pertinentes; explicita supuestos.
5. Cuándo el diseño sí es legítimo: límites de la crítica y condiciones que justifican mantenerlo.
6. Ejemplo mínimo antes y después: comportamiento que debe conservarse y problema concreto que se corrige.
7. Refactorización incremental: pasos, criterios de verificación, alternativas y riesgos de la migración; evita sustituir un patrón por otro sin necesidad demostrable.
8. Relación con patrones GoF, ideas clave y referencias: enlaza explicaciones existentes y distingue fuentes consultadas de lecturas recomendadas.

## Ejemplos, diagramas y fuentes

Explica en español e introduce términos ingleses donde ayuden. Emplea prosa conectada y ejemplos conceptuales breves. Utiliza tablas y diagramas Mermaid cuando aclaren mecanismos o decisiones, no para llenar una cuota. Si un fragmento necesita un lenguaje, usa la preferencia vigente o acuerda el lenguaje si afecta materialmente al resultado; no generes las siete variantes.

La redacción de este capítulo no incluye automáticamente ejercicios completos, proyectos ejecutables ni bancos de entrevistas. Si también se solicitan, aplica [ejemplos.md](ejemplos.md) o [entrevistas.md](entrevistas.md) y respeta las rutas ya acordadas; para entregables transversales sin destino definido, acuerda ese destino sin trasladarlos arbitrariamente a una familia GoF.

Investiga las afirmaciones sustantivas con fuentes primarias y documentación oficial pertinente. Comprueba historia, atribuciones y semántica técnica antes de afirmarlas. No inventes citas, páginas, resultados medidos ni ejecuciones. Si no puedes verificar algo necesario, señala la limitación y no lo presentes como verificado. No describas mejoras de rendimiento como hechos sin evidencia contextualizada.

## Actualización del seguimiento

Al guardar el capítulo, actualiza `04-antipatrones/README.md`: convierte la ruta prevista en enlace real, conserva el ID y actualiza únicamente las columnas con evidencia. Teoría redactada puede marcarse ✅ con enlace y etiqueta «Borrador pendiente de revisión»; no equivale a revisión final ni completa ejemplos, preguntas o respuestas. Conserva el temario acordado y las decisiones pendientes ajenas al capítulo.

Actualiza el resumen del README raíz si cambia el estado agregado del bloque: usa ◐ cuando haya avance parcial y enlaza el seguimiento detallado. Mantén índices, anclas y retornos sincronizados en los README afectados. Una aprobación del temario o un archivo vacío no acredita contenido desarrollado.

## Revisión y cierre de redacción

Comprueba correspondencia con el alcance confirmado, coherencia conceptual, fuentes, enlaces locales, navegación, ejemplos y diagramas. Ejecuta comprobaciones de código solo cuando correspondan y puedas realizarlas; documenta las pendientes sin simular resultados.

Entrega la ruta del capítulo, lo desarrollado, el seguimiento actualizado y limitaciones materiales. Preséntalo como borrador pendiente de revisión salvo que el usuario solicite versión final y se haya completado la revisión correspondiente. Integra el feedback posterior sobre ese capítulo sin reiniciar la definición del temario ni ampliar el alcance. Crear un commit de esta redacción es una tarea separada de los cambios a plantillas de prompts, según `AGENTS.md`.

## Activación breve

> Lee `prompts/instrucciones.md` y usa `prompts/redactar-antipatrones.md` para redactar [ID y título] conforme al alcance confirmado en `04-antipatrones/README.md` y a [ajustes explícitos, si existen]. Guarda el capítulo, actualiza el seguimiento y entrega el borrador. No generes implementaciones completas ni entrevistas salvo que las solicite.
