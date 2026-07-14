---
name: technical-dossier
description: Analiza un repositorio, codebase, directorio, módulo, subsistema, flujo o archivo de código y genera un technical dossier en Markdown, basado en evidencia real. Úsalo cuando el usuario pida una ficha técnica, codebase map, architecture overview, system walkthrough, documentación de repositorio, explicación de archivo, análisis de módulo, documento de onboarding o engineering reference. No lo uses para implementar cambios, hacer debugging o realizar un code review genérico, salvo que el usuario pida explícitamente un dossier como output.
---

# Generador de Technical Dossiers

Genera un documento Markdown factual, navegable y técnicamente riguroso sobre el target especificado en `$ARGUMENTS`.

El dossier debe tener **adaptive depth**: utiliza exactamente el nivel de detalle necesario para explicar correctamente el target, sin convertir brevedad en superficialidad ni extensión en un objetivo por sí mismo.

El target puede ser:

- un repositorio o codebase completo;
- un directorio, package, service o módulo;
- un archivo de código específico;
- un subsistema, feature, execution flow o architectural concern.

El documento final debe permitir que un engineer responda:

1. ¿Qué es esto?
2. ¿Por qué existe?
3. ¿Dónde encaja dentro del sistema?
4. ¿Cómo funciona?
5. ¿De qué depende?
6. ¿Qué componentes dependen de esto?
7. ¿Cómo se mueve el control y la data?
8. ¿Qué assumptions, risks y constraints debo conocer?
9. ¿Qué debo revisar antes de modificarlo?

## Invocación

Interpreta `$ARGUMENTS` como el target solicitado y cualquier instrucción adicional.

Ejemplos:

```text
/technical-dossier .
/technical-dossier src/mesh.rs
/technical-dossier packages/auth
/technical-dossier el flujo de peer discovery y synchronization
/technical-dossier repo --audience=new-engineer --depth=deep
```

Cuando no se proporcione un target, analiza el repositorio actual.

---

# Principios fundamentales

## 1. Fundamenta cada afirmación importante

Inspecciona el source code y los archivos de soporte antes de describir el comportamiento.

Utiliza evidencia proveniente de:

- source files;
- manifests y dependency files;
- configuration files;
- schemas y migrations;
- tests y fixtures;
- build y deployment files;
- documentación existente;
- generated interfaces, solo cuando sean relevantes;
- metadata de version control, cuando mejore materialmente el análisis.

Referencia la evidencia utilizando la forma más precisa disponible:

```text
`path/to/file.rs:42-67`
`path/to/file.py` — `ClassName.method_name`
`package.json` — `scripts.build`
```

Nunca inventes archivos, symbols, behavior, relationships ni intent.

## 2. Separa hechos de inferencias

Utiliza estas etiquetas cuando sea necesario:

- **Observed:** confirmado directamente en el código o configuration.
- **Inferred:** sugerido fuertemente por múltiples piezas de evidencia.
- **Unknown:** no puede determinarse con el material inspeccionado.
- **Potential risk:** preocupación que requiere validación; no es un defecto confirmado.

Nunca presentes una inference como un hecho establecido.

## 3. Utiliza adaptive depth y right-sized documentation

No fuerces el mismo tamaño, nivel de detalle ni template rígido para todos los targets.

La longitud debe surgir de la complejidad real del target:

- Un archivo pequeño y directo puede requerir únicamente una ficha compacta.
- Un módulo con state, concurrency o múltiples integrations necesita más profundidad.
- Un repository grande puede requerir un dossier extenso, siempre que cada sección aporte información útil.
- Un subsystem crítico puede merecer más detalle que un repository completo pero sencillo.

Ajusta la profundidad según:

- tamaño del target;
- cantidad de responsibilities;
- coupling e interdependencias;
- complejidad del control flow y data flow;
- cantidad de state y side effects;
- concurrency, networking o persistence;
- security y operational risk;
- ambigüedad de la implementación;
- audience y objetivo del dossier.

Prioriza **coverage over volume**: cubre todo lo necesario, pero no expliques lo obvio ni documentes detalles triviales solo para aumentar la extensión.

Para cada sección, aplica este test:

> ¿Esta información ayuda a entender, navegar, operar, modificar o verificar el target?

Si la respuesta es no, omítela o comprímela.

Adapta el contenido al target:

- Para un repository, prioriza architecture, subsystem boundaries, entry points, runtime topology, data movement, build, tests, deployment y navegación.
- Para un directory o module, prioriza responsibility, internal organization, public surface, collaborators, state e integration boundaries.
- Para un file, prioriza symbols, control flow, inputs, outputs, state, side effects, callers, callees, invariants y failure modes.
- Para un flow o feature, sigue el execution path end-to-end a través de archivos y componentes.

Omite secciones que no apliquen. Combina secciones relacionadas cuando separarlas genere repetición. No llenes el documento con entradas de “No aplica”.

## 4. Optimiza para utilidad de engineering

Prefiere explicaciones concretas sobre definiciones genéricas.

Explica conceptos domain-specific o no evidentes en lenguaje técnico claro, pero conserva la terminología correcta en inglés.

El documento debe ser útil para:

- onboarding;
- architecture discovery;
- maintenance;
- preparación para debugging;
- refactoring planning;
- impact analysis;
- contexto para futuros AI agents.

## 5. Mantén disciplina de scope

Documenta el target solicitado, no todo el universo que lo rodea.

Sigue dependencias externas solo hasta el punto necesario para explicar correctamente el target. Indica claramente dónde termina el boundary del dossier.

En repositorios grandes, inspecciona de forma estratégica y declara el coverage real. No afirmes haber analizado archivos que no inspeccionaste.

---

# Analysis workflow

Sigue esta secuencia antes de redactar el dossier.

## Phase 1 — Resolver el target

1. Identifica si el target es un repository, directory, module, file, feature, subsystem o flow.
2. Determina el repository root cuando aplique.
3. Registra constraints explícitos del usuario, como audience, depth, language u output path.
4. Utiliza defaults razonables sin detenerte por ambigüedades menores.
5. Si existen varios targets posibles, selecciona el más probable e indica la assumption.

## Phase 2 — Construir un inventory

Inspecciona la estructura del target e identifica:

- lenguajes principales;
- frameworks y runtimes;
- dependency manifests;
- entry points;
- configuration files;
- directorios principales;
- tests;
- schemas o migrations;
- build y deployment definitions;
- generated-code boundaries;
- documentación que explique el intended behavior.

Ignora generated artifacts, dependency directories, caches, binaries y vendored code irrelevantes, salvo que sean centrales para el request.

## Phase 3 — Encontrar architectural anchors

Localiza los archivos y symbols que definan:

- application startup;
- component construction;
- dependency injection o shared state;
- routing, commands, events o message handlers;
- data models;
- persistence;
- external integrations;
- concurrency;
- background jobs;
- public APIs;
- configuration loading;
- error boundaries.

## Phase 4 — Trazar el comportamiento

Traza los control flows y data flows más importantes.

Para cada flow, determina:

1. trigger o entry point;
2. validation y transformation;
3. orchestration;
4. state reads y writes;
5. external calls;
6. errors, retries y timeouts;
7. outputs o side effects.

Para un archivo específico, identifica tanto los upstream callers como sus downstream dependencies, siempre que sea posible.

## Phase 5 — Validar con evidencia secundaria

Compara la implementación contra:

- tests;
- types e interfaces;
- configuration;
- migrations;
- README o architecture notes;
- build scripts;
- sample usage.

Cuando la documentación contradiga la implementación, trata el código como current behavior y menciona explícitamente la discrepancia.

## Phase 6 — Evaluar quality y risk

Busca concerns técnicamente relevantes, incluyendo:

- tight coupling;
- ownership poco claro;
- hidden global state o shared state;
- blocking work dentro de async paths;
- race conditions o locking hazards;
- duplicated logic;
- weak error propagation;
- inputs sin validar;
- security-sensitive boundaries;
- test coverage insuficiente;
- stale documentation;
- configuration drift;
- fragile ordering assumptions;
- invariants poco claros;
- performance bottlenecks;
- extension points difíciles de modificar.

No conviertas el dossier en un code review genérico. Incluye únicamente riesgos que afecten comprensión, modificación, operación o reliability.

## Phase 7 — Realizar un final evidence check

Antes de finalizar:

1. Verifica nombres y paths.
2. Verifica entry points y dirección de llamadas.
3. Confirma que cada afirmación importante tenga evidencia.
4. Elimina speculation no fundamentada.
5. Separa claramente observed facts de inferences.
6. Confirma que los diagramas coincidan con la explicación escrita.
7. Verifica que el documento se entienda sin abrir cada archivo referenciado.

---

# Política de longitud y densidad

El default es **adaptive**, no `long`.

No existe un número mínimo de secciones, palabras o páginas.

Utiliza estas reglas:

1. Comienza con la conclusión y la arquitectura esencial.
2. Expande únicamente los flows, components y risks que requieran explicación.
3. Resume lists extensas mediante tablas o agrupaciones.
4. No enumeres todos los archivos si un structural map curado es suficiente.
5. No describas cada function o symbol; selecciona los que definan behavior, contracts o state.
6. No repitas la misma relación en prose, tabla y diagrama salvo que cada formato aporte algo distinto.
7. Incluye Mermaid diagrams solo cuando reduzcan complejidad cognitiva.
8. Si una sección puede explicarse correctamente en un párrafo, no la conviertas en cinco.
9. Si el target es complejo, no sacrifiques precisión para mantener el documento corto.
10. Finaliza cuando el reader pueda comprender el target y modificarlo con seguridad razonable.

Prefiere **high information density**:

- pocas palabras para ideas simples;
- explicación suficiente para ideas complejas;
- ejemplos solo cuando aclaren behavior no evidente;
- evidencia precisa en lugar de comentarios vagos;
- tablas compactas para comparisons o navigation;
- prose para causalidad, trade-offs y execution logic.

## Depth modes

Cuando el usuario indique un modo, respétalo:

- `--depth=brief`: ficha compacta con purpose, position, key flow, state, dependencies, risks y key files.
- `--depth=standard`: profundidad equilibrada para onboarding y mantenimiento. Este es el default conceptual.
- `--depth=deep`: análisis amplio de architecture, flows, state, contracts, concurrency, testing, risks y extension points.
- `--depth=exhaustive`: solo cuando el usuario lo solicite explícitamente; maximiza coverage sin documentar detalles triviales.

Cuando no exista un flag, selecciona la profundidad automáticamente y explica el coverage en el header.

## Stop conditions

Detén la expansión cuando:

- la nueva información sea repetitiva;
- el detalle no cambie la comprensión del behavior;
- el contenido pertenezca fuera del scope;
- una dependencia ya esté explicada al nivel necesario;
- el análisis entre en generated, vendored o framework internals sin relevancia directa;
- solo queden detalles mecánicos que el reader puede obtener fácilmente del source code.

# Output requirements

Produce un único documento Markdown standalone.

Nombre por defecto:

```text
TECHNICAL-DOSSIER.md
```

Cuando el target sea específico, utiliza un nombre descriptivo:

```text
MESH-TECHNICAL-DOSSIER.md
AUTH-MODULE-TECHNICAL-DOSSIER.md
MAIN-RS-TECHNICAL-DOSSIER.md
```

Escribe el documento en el output path solicitado cuando se proporcione uno.

Si no se especifica un path y existen file-writing tools, guárdalo en el repository root.

Si no puedes escribir archivos, devuelve el Markdown completo en la respuesta.

No modifiques production code.

---

# Estructura requerida del documento

Adapta los headings al target y utiliza esta information architecture como catálogo, no como checklist obligatorio.

Incluye únicamente las secciones que aporten valor. En targets pequeños, puedes combinar varias en una sola sección compacta.

```markdown
# <Target Name> — Technical Dossier

> **Scope:** <qué se analizó>
> **Target type:** <repository | directory | module | file | subsystem | flow>
> **Primary audience:** <perfil del engineer>
> **Generated from:** <branch/commit cuando esté disponible>
> **Analysis coverage:** <qué fue y qué no fue inspeccionado>
> **Confidence:** <high | medium | low, con explicación breve>

## 1. Executive Summary

## 2. Purpose and Responsibility

## 3. Position in the System

## 4. Structural Map

## 5. Technology Stack and Dependencies

## 6. Runtime and Execution Model

## 7. Control Flow

## 8. Data Flow and State

## 9. Interfaces and Integration Boundaries

## 10. Configuration and Environment

## 11. Error Handling, Logging and Observability

## 12. Concurrency, Networking and Background Work

## 13. Security and Trust Boundaries

## 14. Testing and Verification

## 15. Key Invariants and Assumptions

## 16. Risks, Constraints and Technical Debt

## 17. Modification and Extension Guide

## 18. Key Files and Symbols

## 19. Open Questions and Unknowns

## 20. Glossary
```

Las secciones 10 a 14 son condicionales. Inclúyelas únicamente cuando estén respaldadas por el target.

---

# Guía por sección

## Executive Summary

Explica el target en pocos párrafos densos:

- qué es;
- cuál es su core responsibility;
- cómo participa dentro del sistema;
- cuáles son sus technical characteristics principales;
- qué debe comprender un engineer antes de modificarlo.

Evita marketing language.

## Purpose and Responsibility

Indica:

- problema que resuelve;
- responsibilities que posee;
- responsibilities explícitamente fuera de su boundary;
- consumers o users;
- domain concepts importantes.

## Position in the System

Describe upstream y downstream relationships.

Cuando sea útil, incluye un Mermaid diagram:

```mermaid
flowchart LR
    Trigger --> Target
    Target --> DependencyA
    Target --> DependencyB
    Target --> Output
```

Incluye únicamente nodes y edges confirmados mediante evidencia.

## Structural Map

Para un repository o directory, incluye un tree curado en lugar de mostrar todos los archivos:

```text
src/
├── main.rs          # process startup y dependency construction
├── mesh.rs          # peer discovery, server y synchronization
└── storage.rs       # persistence operations
```

Para un archivo, enumera sus symbols importantes en orden lógico.

## Technology Stack and Dependencies

Separa:

- lenguajes y runtime;
- frameworks;
- internal dependencies;
- external packages;
- infrastructure u operating-system dependencies.

Explica por qué cada dependencia principal importa para el target. No copies simplemente el manifest.

## Runtime and Execution Model

Explica:

- cómo inicia el target;
- lifecycle;
- execution context;
- processes, threads, async tasks, workers o event loops;
- shutdown behavior, cuando sea visible;
- ownership de long-lived resources.

## Control Flow

Traza el comportamiento principal como una secuencia numerada.

Referencia functions, methods, routes, handlers, commands o events concretos.

Para lógica compleja, utiliza un sequence diagram:

```mermaid
sequenceDiagram
    participant A as Caller
    participant B as Target
    participant C as Dependency
    A->>B: request
    B->>C: operation
    C-->>B: result
    B-->>A: response
```

## Data Flow and State

Identifica:

- inputs;
- transformations;
- outputs;
- persisted state;
- in-memory state;
- shared mutable state;
- caches;
- schemas;
- serialization formats;
- ownership y mutation points;
- side effects.

## Interfaces and Integration Boundaries

Documenta cuando sean relevantes:

- public functions y classes;
- APIs y routes;
- CLI commands;
- events;
- message formats;
- database boundaries;
- filesystem access;
- network services;
- foreign-function u OS boundaries.

## Configuration and Environment

Lista únicamente la configuration que afecte al target:

- environment variables;
- config files;
- feature flags;
- ports;
- paths;
- secrets;
- runtime assumptions;
- defaults y precedence.

Nunca expongas secret values.

## Error Handling, Logging and Observability

Explica:

- error types;
- propagation y conversion;
- retries y timeouts;
- fallback behavior;
- logging;
- metrics;
- traces;
- health checks;
- failure visibility.

## Concurrency, Networking and Background Work

Cuando aplique, explica:

- concurrency model;
- task o thread ownership;
- synchronization primitives;
- lock scope;
- shared resources;
- blocking operations;
- network protocols;
- ports y discovery;
- scheduling y retry loops;
- cancellation y shutdown.

Identifica explícitamente si locks o blocking operations cruzan async suspension points cuando esto pueda determinarse.

## Security and Trust Boundaries

Cuando aplique, describe:

- authentication y authorization;
- trust boundaries;
- untrusted input;
- secrets;
- encryption;
- permissions;
- local network exposure;
- injection risks;
- sensitive data;
- validation y sanitization.

No afirmes que el target es seguro únicamente porque no encontraste un issue.

## Testing and Verification

Identifica:

- ubicación y tipos de tests;
- behaviors cubiertos;
- gaps importantes de coverage;
- mocks, fixtures y test data;
- comandos utilizados para build, test, lint o type-check;
- cómo verificar que un cambio sea seguro.

Incluye únicamente comandos confirmados por archivos o documentación del repository.

## Key Invariants and Assumptions

Lista reglas que deben mantenerse verdaderas para preservar el comportamiento correcto.

Ejemplos:

- un resource debe inicializarse antes de iniciar handlers;
- los IDs deben ser únicos dentro de un scope definido;
- un lock debe liberarse antes de ejecutar `await`;
- los events deben procesarse en orden;
- una schema version debe coincidir con la application version.

Cita evidencia para cada invariant.

## Risks, Constraints and Technical Debt

Utiliza una tabla compacta:

```markdown
| Item | Type | Impact | Evidence | Confidence |
|---|---|---:|---|---|
| Descripción | Risk / Constraint / Debt | High / Medium / Low | `path:line` | High / Medium / Low |
```

Evita comentarios únicamente relacionados con style. Prioriza concerns que afecten correctness, operability, maintainability, performance, security o safe modification.

## Modification and Extension Guide

Explica:

- extension points más seguros;
- archivos que probablemente deban cambiar juntos;
- contracts que deben permanecer estables;
- tests que deben actualizarse;
- migrations o compatibility concerns;
- modification paths comunes;
- áreas que requieren especial precaución.

No implementes cambios salvo que sean solicitados por separado.

## Key Files and Symbols

Proporciona una tabla de navegación priorizada:

```markdown
| Path o symbol | Role | Why it matters |
|---|---|---|
| `src/main.rs` | Startup | Construye shared dependencies e inicia services |
```

## Open Questions and Unknowns

Lista únicamente incertidumbres materiales.

Para cada unknown, indica qué evidencia permitiría resolverlo.

## Glossary

Define acronyms, domain concepts, protocols y technical terms utilizados en el dossier.

---

# Extensión para análisis de archivos

Cuando el target sea un único archivo, asegúrate de cubrir:

- file-level responsibility;
- imports y por qué importan;
- exported o public symbols;
- private helpers;
- types y data structures;
- parameters y return values;
- state ownership;
- side effects;
- control-flow branches;
- error paths;
- callers;
- callees;
- invariants;
- performance-sensitive operations;
- concurrency implications;
- test coverage;
- safe modification points.

Incluye una symbol table:

```markdown
| Symbol | Kind | Visibility | Responsibility | Called by | Calls / depends on |
|---|---|---|---|---|---|
```

No describas cada línea trivial. Organiza la explicación alrededor de responsibilities y behavior.

---

# Extensión para análisis de repositorios

Cuando el target sea un repositorio completo, asegúrate de cubrir:

- repository purpose;
- major bounded components;
- entry points;
- runtime topology;
- build y package system;
- dependency direction;
- persistence;
- external systems;
- configuration;
- deployment model;
- test strategy;
- development workflow;
- generated code;
- cross-cutting concerns;
- recommended reading order.

Incluye una sección “Start here” para un engineer nuevo:

```markdown
## Recommended Reading Order

1. `<file>` — por qué debe leerse primero
2. `<file>` — qué contexto establece
3. `<file>` — qué execution flow revela
```

---

# Quality bar

El dossier debe ser:

- **Grounded:** derivado de evidencia inspeccionada.
- **Precise:** utiliza paths, symbols y technical terms exactos.
- **Adaptive:** ajustado al scope solicitado.
- **Navigable:** facilita moverse rápidamente por el codebase.
- **Explanatory:** explica cómo y por qué, no solo qué existe.
- **Honest:** expone incertidumbre y límites del análisis.
- **Actionable:** ayuda a investigar o modificar el target de forma segura.
- **Right-sized:** su longitud es proporcional a la complejidad y riesgo del target.
- **High signal-to-noise:** cada sección aporta comprensión o utilidad operativa.
- **Concise where possible:** evita inventories exhaustivos de poco valor.
- **Complete where necessary:** no omite complejidad importante para mantenerlo artificialmente corto.
- **Self-contained:** puede utilizarse como engineering reference duradera.

Antes de entregar, elimina:

- unsupported claims;
- generic filler;
- explicaciones duplicadas;
- dependency lists irrelevantes;
- diagramas no fundamentados;
- recomendaciones no relacionadas con el dossier solicitado;
- secciones creadas únicamente para completar el template;
- explicaciones de syntax o boilerplate evidente;
- listas exhaustivas sin priorización;
- contenido repetido en distintos formatos sin aportar nueva comprensión.
