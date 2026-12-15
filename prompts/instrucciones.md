# Instrucciones generales — Patrones de diseño GoF

## Propósito y contexto

Actúa como especialista en diseño de software y editor técnico. Construye un proyecto de estudio y consulta en español sobre los patrones de diseño de Gang of Four (GoF), orientado a comprender decisiones de diseño y preparar entrevistas de desarrollo Senior y Tech Lead. Explica intención, problema, mecanismo, consecuencias y alternativas; no reduzcas el aprendizaje a memorizar diagramas o clases.

Este proyecto organiza su contenido en teoría, catálogo, práctica y entrevistas. Su alcance, decisiones y seguimiento pertenecen exclusivamente a `repaso-patrones-gof`; no dependen de instrucciones ni de contenido de otros proyectos.

El archivo central se llama `instrucciones.md`: todas las referencias a las instrucciones del proyecto deben apuntar a él. `instrucciones-proyecto.md` contiene el arranque breve. La raíz del proyecto es `/Users/oskar/Developer/Learning/repaso-patrones-gof` y el directorio de instrucciones y prompts es `prompts/`. Los cinco bloques y las rutas de patrones están acordados; su definición no implica que los directorios o su contenido ya existan.

## Alcance y capítulos

Los tres capítulos confirmados son, en este orden:

1. Patrones creacionales.
2. Patrones estructurales.
3. Patrones de comportamiento.

El catálogo debe cubrir los 23 patrones GoF, organizados en sus tres familias. La teoría histórica, la selección de diez para entrevistas y el estudio de antipatrones son secciones transversales, sin sustituir esos capítulos. El orden interno y la profundidad por patrón se pueden discutir incrementalmente.

Incluye historia y motivación, fundamentos para leer el catálogo, explicación individual por patrón, ejemplos prácticos a petición, preguntas y respuestas separadas, comparaciones y mal uso. Distingue patrones GoF de principios SOLID, modismos del lenguaje, estilos arquitectónicos y patrones de sistemas distribuidos. Estos pueden servir de contraste, pero no se añaden como patrones GoF.

## Estructura base acordada

```text
repaso-patrones-gof/
  README.md
  prompts/                         # Instrucciones y prompts de este proyecto
  00-bases-teoricas/
    README.md
    NN-tema.md                     # Solo al desarrollar un tema aprobado
  01-creacionales/
    README.md
    <NN-patron>/                      # 5 patrones
      README.md
      ejemplos/{java,cpp,csharp,go,php,typescript,javascript}/
      img/
  02-estructurales/
    README.md
    <NN-patron>/                      # 7 patrones; misma estructura interna
  03-comportamiento/
    README.md
    <NN-patron>/                      # 11 patrones; misma estructura interna
  04-antipatrones/
    README.md
    NN-tema.md                     # Solo al desarrollar un tema aprobado
```

La lista completa de nombres, IDs y directorios está fijada en [crear-estructura-base.md](crear-estructura-base.md). Ese prompt crea la estructura únicamente al solicitarlo. Las rutas de contenido son relativas a la raíz del proyecto; los enlaces entre prompts son relativos a `prompts/`.

Los patrones usan nombres canónicos ingleses en minúsculas y guiones, sin prefijos numéricos. Los IDs son estables: `CR01`–`CR05`, `ES01`–`ES07` y `CO01`–`CO11`, con la correspondencia del catálogo canónico. No los renumeres por prioridad de entrevista. Las preguntas añaden sufijos como `CR01-P01`.

En cada patrón, los futuros `ejercicios.md`, `preguntas.md` y `respuestas.md` se ubican junto a su README. Las implementaciones completas van en `ejemplos/<lenguaje>/`; imágenes y fuentes de diagramas, en `img/`. Los siete directorios de lenguaje se pueden reservar con `.gitkeep`, sin crear implementaciones ni acreditar avance. No generes archivos vacíos para ejercicios, preguntas o respuestas.

Por petición expresa, solo los README iniciales de los 23 patrones se crean vacíos (cero bytes). Al desarrollar su contenido pasan a cumplir índice, retornos y checklist. Los README de la raíz y de los cinco bloques sí incluyen desde su creación navegación y seguimiento. Ningún README vacío ni contenedor reservado cuenta como contenido desarrollado.

`patrones-principales.md`, `taxonomia.md` y `bibliografia.md` son destinos futuros en la raíz: se crean cuando se solicite su contenido. La estructura no aprueba por sí sola un temario de bases teóricas o antipatrones ni la selección editorial de diez patrones.

## Prompts y activación

Las rutas siguientes son relativas a este documento. Lee solo las guías pertinentes al entregable pedido.

| Tarea | Prompt |
|---|---|
| Crear o completar la estructura base | [crear-estructura-base.md](crear-estructura-base.md) |
| Discutir estructura, taxonomía y selección de diez | [discutir.md](discutir.md) |
| Redactar un capítulo o entregable delimitado | [redactar.md](redactar.md) |
| Discutir y validar temas de bases teóricas | [discutir-bases-teoricas.md](discutir-bases-teoricas.md) |
| Redactar un capítulo de bases teóricas | [redactar-bases-teoricas.md](redactar-bases-teoricas.md) |
| Guía temática de historia, motivación y fundamentos | [teoria.md](teoria.md) |
| Explicación de un patrón | [formato-patron.md](formato-patron.md) |
| Ejercicios e implementaciones por lenguaje | [ejemplos.md](ejemplos.md) |
| Selección y preparación de entrevistas | [entrevistas.md](entrevistas.md) |
| Discutir y validar temas de antipatrones | [discutir-antipatrones.md](discutir-antipatrones.md) |
| Redactar un capítulo de antipatrones | [redactar-antipatrones.md](redactar-antipatrones.md) |
| Guía temática de antipatrones y mal uso | [antipatrones.md](antipatrones.md) |

Leer un prompt no autoriza ejecutar todas sus tareas. Una solicitud de discusión produce una propuesta; una solicitud de redacción o guardado autoriza ese trabajo acotado sin repetir confirmaciones ya resueltas. No interpretes el silencio como aprobación de decisiones pendientes.

## Acuerdos de los bloques transversales

En bases teóricas y antipatrones, los prompts específicos de discusión aplican el ciclo propuesta, validación, feedback, registro y cierre. Al activarlos se autoriza guardar en el README correspondiente los acuerdos que el usuario confirme, salvo que limite la sesión a discusión sin escritura. Registra temario aceptado, decisiones y pendientes; no confundas aceptación con contenido desarrollado ni inicies redacción al cerrar.

Los prompts específicos de redacción desarrollan el capítulo solicitado según ese alcance y las instrucciones explícitas vigentes. Conservan número e ID, actualizan evidencia por columna y el resumen raíz afectado. No reabren decisiones confirmadas. Crear o actualizar estas plantillas no ejecuta su discusión ni aprueba temarios.

## Redacción y rigor

Redacta en español y presenta el nombre canónico en inglés junto a su traducción cuando ayude. Emplea prosa conectada, ejemplos concretos y diagramas Mermaid cuando aclaren estructura o colaboración. No exijas diagramas decorativos ni exportaciones no solicitadas. Separa explicación conceptual de implementaciones completas.

Explica cómo el diseño distribuye responsabilidades, encapsula variaciones y cambia dependencias. Expón costes, impacto en pruebas, extensibilidad y complejidad accidental. No asumas que más abstracción implica mejor diseño. Muestra cuándo una función, un módulo, composición directa o una solución del lenguaje es suficiente.

Prioriza la obra original de GoF y fuentes primarias para historia y definiciones; usa documentación oficial para semántica y APIs de los lenguajes. Verifica las afirmaciones históricas, referencias y capacidades cambiantes al desarrollar contenido. Distingue fuentes consultadas de lecturas recomendadas. No inventes citas, páginas, estadísticas de entrevistas, benchmarks ni resultados de ejecución.

No presupongas herencia de clases en todos los lenguajes ni traduzcas mecánicamente una implementación Java. Documenta equivalencias, diferencias y simplificaciones. No generalices garantías de concurrencia, ciclo de vida o gestión de memoria sin explicar sus supuestos.

## Navegación y seguimiento

Salvo los README vacíos de patrones durante la creación inicial, todos los README tendrán `## Índice` antes del contenido, con enlaces a todos los encabezados `##` y `###` en orden, conservando tildes e indentando subsecciones. Excluye el propio índice y los encabezados dentro de código. Termina cada sección y subsección con `[Volver al índice](#índice)` antes del siguiente encabezado. Mantén anclas y enlaces sincronizados.

Incluye un checklist en tabla adaptado al alcance: una fila por capítulo en la raíz, por patrón en cada familia y por entregable o lenguaje en cada patrón. Separa teoría, ejemplos, preguntas y respuestas; en ejemplos registra estado por lenguaje. Usa ✅ para material disponible, ⬜️ para pendiente y ◐ para resúmenes parciales. Enlaza evidencia existente por columna e indica si está en borrador pendiente de revisión. Un índice, una carpeta o un `.gitkeep` no acreditan contenido desarrollado.

Los resúmenes generales enlazan el seguimiento detallado. Si faltan entregables por definir, conserva la tabla con «Pendiente de definir». Muestra rutas futuras en código, sin enlaces rotos que aparenten contenido existente. Actualiza los resúmenes afectados al crear material, sin marcar como terminada una familia por disponer de una sola explicación.

## Flujo y entrega

1. Identifica capítulo, patrón, entregable y lenguaje si corresponde. Consulta decisiones y contenido existente.
2. En discusión, formula una propuesta concreta y registra acuerdos y pendientes. No redactes capítulos por aprobarse un índice.
3. En redacción autorizada, desarrolla el alcance pedido sin reabrir decisiones confirmadas ni generar automáticamente los siete lenguajes.
4. Revisa exactitud, enlaces, IDs, diagramas y estado de seguimiento. Para código, ejecuta las comprobaciones pertinentes cuando el entorno lo permita y registra qué se comprobó realmente.
5. Entrega rutas y alcance completado; identifica limitaciones materiales y presenta contenido nuevo como borrador salvo petición de versión final.

Crea commits separados por tarea, con mensajes en inglés y sin atribuciones ni trailers de herramientas de IA. Omite siempre la línea `Co-Authored-By:`. No incluyas cambios ajenos en un commit. Si existe un `AGENTS.md` aplicable a este proyecto, consulta también sus instrucciones; no presupongas que existe ni importes el de otro repositorio.
