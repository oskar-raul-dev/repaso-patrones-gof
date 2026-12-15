# Crear la estructura base — Patrones de diseño GoF

Lee [instrucciones.md](instrucciones.md). Ejecuta este prompt únicamente cuando se solicite crear o completar la estructura base. Trabaja en `/Users/oskar/Developer/Learning/repaso-patrones-gof`; no modifiques otros proyectos.

## Objetivo y límites

Crea los cinco bloques acordados, las carpetas de los 23 patrones GoF y los contenedores de sus futuros ejemplos y recursos. Esta tarea prepara directorios y navegación; no redacta teoría, ejercicios, código ni entrevistas. Conserva intacto todo contenido existente.

## Directorios principales

```text
repaso-patrones-gof/
├── README.md
├── prompts/                         # Conservar las instrucciones y prompts existentes
├── 00-bases-teoricas/
│   └── README.md
├── 01-creacionales/
│   ├── README.md
│   └── <NN-patron>/                    # Cinco patrones según la tabla canónica
├── 02-estructurales/
│   ├── README.md
│   └── <NN-patron>/                    # Siete patrones según la tabla canónica
├── 03-comportamiento/
│   ├── README.md
│   └── <NN-patron>/                    # Once patrones según la tabla canónica
└── 04-antipatrones/
    └── README.md
```

## Catálogo canónico de nombres e IDs

Esta tabla fija la relación entre ID, nombre y directorio. No añadas números a los nombres de las carpetas de patrones ni cambies los IDs por el orden de estudio o la selección de entrevistas.

| ID | Patrón | Directorio relativo a la raíz |
|---|---|---|
| CR01 | Abstract Factory | `01-creacionales/01-abstract-factory/` |
| CR02 | Builder | `01-creacionales/02-builder/` |
| CR03 | Factory Method | `01-creacionales/03-factory-method/` |
| CR04 | Prototype | `01-creacionales/04-prototype/` |
| CR05 | Singleton | `01-creacionales/05-singleton/` |
| ES01 | Adapter | `02-estructurales/01-adapter/` |
| ES02 | Bridge | `02-estructurales/02-bridge/` |
| ES03 | Composite | `02-estructurales/03-composite/` |
| ES04 | Decorator | `02-estructurales/04-decorator/` |
| ES05 | Facade | `02-estructurales/05-facade/` |
| ES06 | Flyweight | `02-estructurales/06-flyweight/` |
| ES07 | Proxy | `02-estructurales/07-proxy/` |
| CO01 | Chain of Responsibility | `03-comportamiento/01-chain-of-responsibility/` |
| CO02 | Command | `03-comportamiento/02-command/` |
| CO03 | Interpreter | `03-comportamiento/03-interpreter/` |
| CO04 | Iterator | `03-comportamiento/04-iterator/` |
| CO05 | Mediator | `03-comportamiento/05-mediator/` |
| CO06 | Memento | `03-comportamiento/06-memento/` |
| CO07 | Observer | `03-comportamiento/07-observer/` |
| CO08 | State | `03-comportamiento/08-state/` |
| CO09 | Strategy | `03-comportamiento/09-strategy/` |
| CO10 | Template Method | `03-comportamiento/10-template-method/` |
| CO11 | Visitor | `03-comportamiento/11-visitor/` |

## Estructura dentro de cada patrón

```text
<familia>/<NN-patron>/
├── README.md
├── ejemplos/
│   ├── java/.gitkeep
│   ├── cpp/.gitkeep
│   ├── csharp/.gitkeep
│   ├── go/.gitkeep
│   ├── php/.gitkeep
│   ├── typescript/.gitkeep
│   └── javascript/.gitkeep
└── img/
    └── .gitkeep
```

Por solicitud expresa, el `README.md` inicial de cada patrón debe estar vacío (cero bytes). Es una excepción limitada a esta creación inicial: no significa que la teoría esté disponible. Cuando se empiece a redactar ese README, aplica índice, retornos y checklist según `instrucciones.md` y `formato-patron.md`.

Los directorios de los siete lenguajes son reservas, no implementaciones. `.gitkeep` permite conservarlos en Git y no acredita avance. No crees proyectos de compilación, dependencias, código ni README de ejemplos hasta que se solicite ese lenguaje. `img/` almacena los diagramas y sus fuentes cuando existan.

Los futuros `ejercicios.md`, `preguntas.md` y `respuestas.md` irán directamente en la carpeta del patrón. No crees archivos vacíos para ellos. No añadas carpetas de ejercicios o entrevistas que dupliquen esas rutas. En cada lenguaje, crea `src/`, `tests/` u otra estructura únicamente al desarrollar el ejemplo y de forma idiomática.

## README de navegación y seguimiento

Crea un README general y uno por cada uno de los cinco bloques, salvo que ya existan. Estos README de navegación sí deben tener contenido mínimo: propósito, `## Índice`, enlaces existentes y tabla de seguimiento con retornos al índice.

- En la raíz, registra una fila por bloque y enlaza el seguimiento detallado.
- En cada familia, registra una fila por patrón, con ID y enlace a su README. Aclara que esos README están vacíos y pendientes de desarrollo.
- Separa teoría, ejemplos, preguntas y respuestas; marca todas las columnas de contenido como ⬜️. La creación de directorios no completa ninguna.
- En `00-bases-teoricas/README.md` y `04-antipatrones/README.md`, usa una fila «Pendiente de definir» mientras no exista un desglose aprobado. No conviertas los temas propuestos en los prompts en capítulos confirmados.
- Deja `patrones-principales.md`, `taxonomia.md` y `bibliografia.md` como destinos futuros, sin archivos vacíos ni enlaces rotos. Esta tabla canónica fija la ubicación de patrones, pero no desarrolla su teoría ni confirma la selección de diez.

## Ejecución segura e idempotente

1. Consulta instrucciones aplicables e inventaría el estado del proyecto y de Git. Identifica contenido o cambios previos.
2. Crea únicamente directorios ausentes. Antes de crear un archivo, comprueba que no exista. Nunca trunques un README existente ni sobrescribas contenido para dejarlo vacío.
3. Crea los 23 README vacíos y los `.gitkeep` de reservas ausentes. Si una reserva contiene material, consérvalo.
4. Crea los README de navegación ausentes. Si ya existen, actualiza solo enlaces y seguimiento pertinentes conservando su contenido y estado real; no restablezcas avances a pendiente.
5. Comprueba los 23 patrones únicos, distribuidos en 5/7/11, sus IDs, los siete directorios de lenguaje y `img/` en cada patrón. Comprueba que los README recién creados de patrones tienen cero bytes y que los enlaces de navegación resuelven.
6. Revisa índices, anclas y retornos de los README de navegación. Verifica que ni carpetas ni `.gitkeep` estén contados como contenido desarrollado y que todas las referencias de teoría usen `00-bases-teoricas/`.
7. Entrega un árbol resumido y los archivos creados o actualizados. Si se registra en Git, crea un commit exclusivo para esta tarea, en inglés y sin trailers de atribución. Excluye cambios ajenos.

Ejecutar otra vez el prompt debe completar únicamente lo que falte y conservar cualquier contenido desarrollado desde la primera ejecución.

## Activación breve

> Lee `prompts/instrucciones.md` y ejecuta `prompts/crear-estructura-base.md` en `/Users/oskar/Developer/Learning/repaso-patrones-gof`. Crea los cinco bloques y los 23 patrones con sus README iniciales vacíos, reservas de ejemplos e imágenes y README generales de navegación y seguimiento. Conserva todo contenido existente y no redactes teoría ni implementaciones.
