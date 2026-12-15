# Discusión, validación y cierre — Antipatrones

Lee [instrucciones.md](instrucciones.md), [antipatrones.md](antipatrones.md), `04-antipatrones/README.md` y las decisiones existentes. Las rutas de contenido son relativas a la raíz de `repaso-patrones-gof`. Este prompt aplica el mismo ciclo de discusión que el del otro bloque transversal.

## Alcance y estado inicial

Identifica si se discute el temario del bloque, un nuevo tema o la revisión de un capítulo acordado. Conserva decisiones previas; no replantees el bloque entero por una solicitud puntual. Revisa el contenido y distingue acuerdos, propuestas y cuestiones sin resolver. Si el README no existe, créalo cuando debas registrar una decisión con las convenciones de navegación y seguimiento.

La activación de este prompt autoriza registrar en el README las decisiones que el usuario confirme durante la conversación. No autoriza aprobar temas, redactar capítulos ni desarrollar ejemplos por iniciativa propia. Si el usuario pide solo discusión en chat o prohíbe guardar, respeta ese límite.

## 1. Propuesta y validación del tema

Distingue antipatrón reconocido, olor de diseño y mal uso de un patrón. Verifica el nombre y su atribución; si es una etiqueta didáctica, indícalo. Evalúa síntomas, consecuencias y contexto de uso legítimo. Los casos de `antipatrones.md` son candidatos, no un temario aprobado.

Presenta una propuesta concreta en una tabla con ID propuesto, título, objetivo de aprendizaje, justificación, contenido incluido, exclusiones, prerrequisitos, profundidad, ruta prevista y relaciones o solapamientos. Sugiere IDs `AP01`, `AP02`, etc., solo para temas nuevos; confirma su correspondencia y conserva los IDs existentes. Propón rutas `04-antipatrones/NN-tema.md`, sin crear todavía esos archivos ni renumerar capítulos acordados.

Expón dudas técnicas y alternativas. Pide feedback sobre inclusión, título, alcance y orden. La evidencia técnica permite recomendar; la aprobación del usuario confirma el alcance. No interpretes el silencio ni la aprobación de un apartado como aceptación del conjunto.

## 2. Loop de feedback

En cada ronda:

1. Resume cómo interpretaste el feedback y qué partes quedaron confirmadas.
2. Presenta la propuesta revisada y explica los cambios, conservando lo ya acordado.
3. Separa temas aceptados, descartados, aplazados y pendientes de decisión; no uses ✅ de contenido para representar aprobación.
4. Plantea únicamente las decisiones abiertas que impidan consolidar el alcance.
5. Espera la respuesta necesaria y repite hasta obtener confirmación explícita del tema y su alcance, o hasta que el usuario decida aplazarlo o descartarlo.

No repitas una aprobación ya obtenida. Si el usuario confirma un tema y deja otros abiertos, registra el primero y continúa la discusión de los restantes. Si solicita corregir una decisión confirmada, actualízala indicando qué cambió; no conserves versiones contradictorias como vigentes.

## 3. Registro en el README

Tras cada confirmación explícita, actualiza `04-antipatrones/README.md` directamente, sin pedir de nuevo permiso para guardar. Registra:

- En `## Temario acordado`: ID, título, objetivo, alcance y exclusiones, prerrequisitos, profundidad, orden y ruta prevista de cada tema aceptado.
- En `## Decisiones y pendientes`: acuerdos relevantes, descartes con su motivo y cuestiones aún abiertas, distinguiendo claramente su estado. No mezcles temas pendientes con el temario confirmado.
- En `## Seguimiento`: una fila por tema confirmado y columnas independientes de teoría, ejemplos, preguntas y respuestas. Un tema aprobado mantiene ⬜️ hasta existir contenido real. Conserva estados respaldados por evidencia si ya se ha desarrollado material.

Sustituye «Pendiente de definir» únicamente cuando existan temas acordados; si la definición es parcial, indícalo. Las rutas futuras se muestran en código, sin enlaces a capítulos inexistentes. Los documentos existentes se enlazan como evidencia y se identifican como borrador cuando corresponda.

Actualiza `## Índice` y los retornos de todas las secciones y subsecciones del README, preservando títulos y contenido válidos. Actualiza el resumen del README raíz solo si cambió información que este refleja; aprobar el temario no completa su teoría ni sus otros entregables.

## 4. Cierre de la discusión

Cierra cuando el usuario confirme la propuesta vigente o decida terminar, aplazar o descartar la discusión. Comprueba que el README refleja todos los acuerdos confirmados. Entrega un resumen con temas y alcance aceptados, decisiones pendientes, rutas previstas y enlace al README actualizado.

Si quedan decisiones abiertas, declara cierre parcial o discusión aplazada; no anuncies todo el temario como aprobado. No inicies la redacción al cerrar. El siguiente paso será una solicitud de desarrollo mediante [redactar-antipatrones.md](redactar-antipatrones.md).

## Activación breve

> Lee `prompts/instrucciones.md` y usa `prompts/discutir-antipatrones.md` para discutir [el temario / el tema]. Valida su pertinencia y alcance conmigo, aplica el loop de feedback y registra en `04-antipatrones/README.md` las decisiones que confirme. Cierra con acuerdos y pendientes, sin redactar todavía el capítulo.
