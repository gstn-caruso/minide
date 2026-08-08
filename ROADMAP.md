# Roadmap de minide

> Estado: borrador inicial · 2026-08-07 · branch `docs/roadmap`
> Este documento define **qué construimos y en qué orden**. Las decisiones de arquitectura
> que lo sostienen viven en [`docs/adr/`](docs/adr/README.md).

---

## 1. Qué es minide

**Un IDE para _leer_ código —de cualquier lenguaje— pensado para dos lectores a la vez: una persona y un agente.**

La mayoría de los IDEs tratan la comprensión de código como el paso previo a escribirlo.
minide invierte la prioridad: navegar, entender y anotar es el producto; editar y
refactorizar es la consecuencia. Y como el índice que hace posible la navegación es el
mismo que necesita un agente tipo Claude Code para no leer el repo entero, ese índice se
expone como superficie pública de primera clase, no como detalle interno.

De ahí salen las tres apuestas del proyecto:

1. **Cualquier lenguaje, desde el día uno.** El soporte base es sintáctico y universal
   (tree-sitter); la precisión semántica se suma por lenguaje vía LSP cuando hay servidor
   disponible. Ver [ADR-0003](docs/adr/0003-lenguajes-tree-sitter-mas-lsp.md).
2. **El índice es API pública.** MCP, RPC local y un formato en disco documentado. Un
   agente puede preguntar "quién llama a `X`" en vez de leer 40 archivos.
   Ver [ADR-0006](docs/adr/0006-superficie-para-agentes.md).
3. **Anotaciones locales que sobreviven al código.** Notas ancladas a rangos, que se
   re-resuelven cuando el código se mueve, y que el agente también puede leer.
   Ver [ADR-0007](docs/adr/0007-anotaciones-locales.md).

---

## 2. Principios

- **Aburrido a propósito.** Java LTS, sin frameworks, sin magia. Si se puede escribir en
  casa en un día, se escribe en casa. ([ADR-0002](docs/adr/0002-java-lts-sin-frameworks.md))
- **Lo más simple que pueda funcionar.** Nada de código para futuros hipotéticos. Tres
  líneas parecidas antes que una abstracción prematura.
- **Cada hito entrega algo usable.** No hay fases de "infraestructura" que no se puedan
  probar. Si un hito no cambia lo que una persona puede hacer con minide, está mal cortado.
- **Honestidad sobre la precisión.** Toda respuesta del índice dice de dónde viene:
  semántica, sintáctica o textual. Un agente que no sabe cuánto confiar en una respuesta
  toma peores decisiones que uno que sabe que la respuesta es aproximada.
- **TDD y Tidy First.** Todo cambio de comportamiento entra por un test que falla primero;
  la limpieza estructural va en commits separados.

---

## 3. No-goals (explícitos, y por ahora)

Lo que minide **no** va a hacer, para que el alcance no se derrame:

| No-goal | Por qué |
|---|---|
| **Integración con git o cualquier VCS** | Decisión explícita del proyecto. Hay herramientas excelentes y el costo de hacerlo bien es enorme. Ver [ADR-0008](docs/adr/0008-sin-integracion-vcs.md). |
| **Compilar, correr o debuggear** | minide no ejecuta el código del usuario. Sin build system, sin run configurations, sin debugger. |
| **Escribir un compilador o type-checker propio** | La semántica precisa se delega a los language servers que ya existen. |
| **Sistema de plugins / marketplace** | No hasta que el núcleo esté estable. Un API de extensión temprano congela decisiones que todavía no tomamos. |
| **Desarrollo remoto, colaboración en vivo, terminal integrada** | Fuera del foco. |
| **Ser un editor cómodo para escribir código nuevo** | Se edita para refactorizar y para anotar, no para tipear features enteras. |

Que algo esté acá no significa "nunca": significa **no antes de M7**, y solo si el núcleo
lo pide.

---

## 4. Arquitectura en una imagen

```mermaid
flowchart TB
    subgraph consumidores["Consumidores"]
        UI["UI Swing<br/>(navegar, anotar, refactorizar)"]
        AG["Agentes<br/>(Claude Code vía MCP)"]
        CLI["CLI / scripts<br/>(JSON)"]
    end

    subgraph superficie["Superficie · JSON-RPC 2.0 (ADR-0006)"]
        MCP["Servidor MCP"]
        RPC["RPC local"]
    end

    subgraph nucleo["Núcleo headless"]
        Q["Motor de consultas<br/>(escalera de precisión)"]
        RF["Motor de refactors<br/>(ADR-0009)"]
        AN["Anotaciones<br/>(ADR-0007)"]
        IDX["Índice en disco<br/>(ADR-0005)"]
    end

    subgraph lenguajes["Capa de lenguajes (ADR-0003)"]
        TS["tree-sitter vía FFM<br/>sintaxis · universal"]
        LSP["Clientes LSP<br/>semántica · por lenguaje"]
    end

    FS["Workspace<br/>(archivos + watcher)"]

    UI --> Q
    AG --> MCP --> Q
    CLI --> RPC --> Q
    Q --> IDX
    Q --> LSP
    RF --> Q
    AN --> IDX
    IDX --> TS
    TS --> FS
    LSP --> FS
```

La regla que ordena todo: **el núcleo no conoce a la UI**. La UI es un consumidor más del
mismo motor de consultas que consume un agente. Si algo se puede hacer en la UI pero no por
RPC, es un bug de diseño. ([ADR-0010](docs/adr/0010-ui-swing.md))

---

## 5. Hitos

Cada hito declara **qué se puede hacer al terminarlo** (el "ship"), su alcance, sus
criterios de aceptación verificables y sus riesgos. No hay estimaciones en semanas: el
orden importa, la fecha no.

### M0 · Esqueleto que camina

**Ship:** `minide open <dir>` abre una ventana con el árbol de archivos del proyecto y
muestra el contenido de un archivo en texto plano.

- Toolchain: JDK 25 LTS + Maven multi-módulo (`core`, `lang`, `index`, `rpc`, `ui`, `cli`).
  *Nota: no hay JDK ni Maven instalados en la máquina — instalarlos es parte de este hito.*
- JUnit 5 como única dependencia de test; CI en GitHub Actions corriendo `mvn verify`.
- Modelo de workspace mínimo: abrir un directorio, listar archivos, leer contenido.
- Ventana Swing: árbol a la izquierda, visor de texto a la derecha.

**Aceptación**
- [ ] CI verde en push y en PR.
- [ ] `mvn verify` corre la suite completa en menos de 30 s.
- [ ] Abrir un repo de ~10k archivos y navegar el árbol sin bloquear la UI.
- [ ] Cero dependencias runtime fuera del JDK.

**Riesgo:** ninguno significativo. Es el hito que fija la disciplina de build y test.

---

### M1 · Capa sintáctica (tree-sitter)

**Ship:** el visor colorea sintaxis y muestra el outline (estructura) de un archivo, para
cualquier lenguaje que tenga grammar.

- Binding in-house a la C API de tree-sitter con la **FFM API** del JDK — sin JNI, sin
  bindings de terceros. ([ADR-0004](docs/adr/0004-tree-sitter-via-ffm.md))
- Carga de grammars compiladas y su versionado; registro de lenguajes por extensión.
- Ejecución de queries `.scm`: `highlights` (color), `locals` (scopes), `folds` (plegado).
- Parseo incremental: al editar, reparsear solo lo que cambió.

**Aceptación**
- [ ] 5 lenguajes soportados end-to-end (propuesta: Java, Python, JavaScript/TypeScript, Go, Markdown).
- [ ] Reparseo incremental de un archivo de 5.000 líneas en < 10 ms (p95, medido).
- [ ] Agregar un lenguaje nuevo = agregar la grammar y sus `.scm`, **cero código Java**.
- [ ] Tests de caracterización: para cada lenguaje, un archivo fixture y su árbol esperado.

**Riesgo:** la FFM API y la distribución de binarios nativos por plataforma
(Linux/macOS/Windows × arquitectura). Mitigación: resolver el empaquetado en este hito, no
en M7, y tener un fallback textual si la grammar no carga.

---

### M2 · Índice y navegación

**Ship:** *minide ya es útil.* Go to definition, find references, búsqueda de símbolos y
"search everywhere" sobre todo el proyecto — sin LSP, funcionando en cualquier lenguaje con
grammar.

- Extracción de definiciones y referencias con queries `tags.scm` + `locals.scm`.
- **Escalera de precisión**: cada resultado se etiqueta `exact` / `syntactic` / `textual`.
  En M2 solo hay `syntactic` y `textual`; la UI y la API ya lo muestran.
- Formato de índice propio en disco, versionado y documentado ([ADR-0005](docs/adr/0005-formato-de-indice.md)).
- Indexado incremental: file watcher (`WatchService`) → reindexar solo lo tocado.
- Persistencia: cerrar y abrir minide no reindexa desde cero.

**Aceptación**
- [ ] Índice en frío de un repo de ~1M LOC en < 60 s en un laptop (medido, con benchmark en CI).
- [ ] `find references` p95 < 50 ms sobre índice tibio.
- [ ] Editar un archivo actualiza el índice en < 200 ms.
- [ ] Reiniciar minide y responder consultas sin reindexar (validación por hash de contenido).
- [ ] Corpus de repos reales como fixtures de test, no proyectos de juguete.

**Riesgo:** el mayor del proyecto. La navegación sintáctica sin resolución de tipos es
aproximada (sobre todo con overloads, herencia y dispatch dinámico). Mitigación: la
escalera de precisión convierte esa limitación en información explícita en vez de en una
mentira, y M5 la corrige donde hay LSP.

---

### M3 · Superficie para agentes

**Ship:** Claude Code se conecta a minide por MCP y contesta "¿quién llama a `X`?" sin leer
el repo.

- Núcleo JSON-RPC 2.0 propio, compartido por las tres superficies ([ADR-0006](docs/adr/0006-superficie-para-agentes.md)).
- Servidor **MCP** (stdio) con las herramientas del núcleo: `search_symbols`,
  `find_references`, `goto_definition`, `outline_file`, `read_range`, `list_annotations`.
- **RPC local** (HTTP/JSON-RPC en loopback) para clientes múltiples.
- **CLI** con salida JSON: `minide refs Foo --json`.
- **Formato en disco documentado**: `docs/index-format.md` con garantías de
  compatibilidad, para que cualquiera lo lea sin proceso corriendo.

**Aceptación**
- [ ] Un agente resuelve tres tareas de comprensión de código con minide usando
      menos tokens que leyendo archivos — medido y documentado como benchmark reproducible.
- [ ] Las tres superficies (MCP, RPC, CLI) comparten el mismo código de consulta: cero
      lógica duplicada (verificado por test).
- [ ] Toda respuesta incluye su nivel de precisión.
- [ ] El formato en disco tiene versión y test de compatibilidad hacia atrás.

**Riesgo:** diseñar herramientas MCP que un modelo use mal (demasiado granulares, o que
devuelvan demasiado). Mitigación: el benchmark de la aceptación es el juez, no la intuición.

---

### M4 · Anotaciones locales

**Ship:** anotar cualquier rango de código con una nota, verla en el margen, buscarla, y que
sobreviva a que el código se mueva o se reformatee. El agente también las lee.

- Almacenamiento fuera del código fuente, en `.minide/` ([ADR-0007](docs/adr/0007-anotaciones-locales.md)).
- **Anclaje en cascada**: rango exacto → path de símbolo vía índice → fingerprint del texto
  → huérfana (y se le avisa a la persona, nunca se descarta en silencio).
- Anotaciones a nivel de rango, de símbolo y de archivo. Búsqueda y filtrado por tag.
- Expuestas por MCP como recursos: el agente ve lo que la persona anotó.

**Aceptación**
- [ ] Corpus de prueba: N archivos anotados + M transformaciones (reformateo, mover
      función, renombrar, insertar arriba) con tasa de re-anclaje correcto medida y publicada.
- [ ] Una anotación nunca se pierde en silencio: o se re-ancla, o aparece como huérfana.
- [ ] Las anotaciones se pueden exportar/importar como texto legible.

**Riesgo:** el re-anclaje es un problema difícil sin solución perfecta. Mitigación: medirlo
en vez de prometerlo, y hacer que el estado "huérfana" sea de primera clase.

---

### M5 · Capa semántica (LSP)

**Ship:** en los lenguajes con language server, las respuestas suben de `syntactic` a
`exact`: goto definition precisa, referencias reales, hover con tipos, diagnósticos.

- Cliente **LSP in-house** (JSON-RPC 2.0 sobre stdio, sobre el mismo núcleo de M3).
- Ciclo de vida de servidores: descubrimiento, arranque perezoso, reinicio, crash isolation.
- Fusión con la capa sintáctica: el LSP **mejora** la respuesta, nunca es requisito. Si el
  servidor no está o se cae, minide sigue funcionando con precisión `syntactic`.
- Sincronización de documentos y diagnósticos en la UI.

**Aceptación**
- [ ] 3 servidores integrados (propuesta: `jdtls`, `pyright`, `gopls`).
- [ ] Comparación medida de precisión LSP vs. sintáctica sobre el corpus de M2
      (falsos positivos y negativos de `find references`).
- [ ] Matar el language server no rompe la navegación: degrada a `syntactic`.
- [ ] El arranque de minide no espera a ningún servidor.

**Riesgo:** los language servers son pesados, lentos de arrancar y de calidad muy despareja.
Mitigación: la arquitectura ya asume que son opcionales, así que el peor caso es el
comportamiento de M2.

---

### M6 · Motor de refactors

**Ship:** renombrar un símbolo en todo el proyecto con preview y undo atómico; extraer e
inline de variables; mover archivos actualizando referencias.

- **Modelo de edición único** (`WorkspaceEdit` propio): toda modificación del código se
  expresa como un conjunto de ediciones de rango, se previsualiza, se aplica atómicamente y
  se deshace de una ([ADR-0009](docs/adr/0009-motor-de-refactors.md)).
- **Refactors sintácticos universales** (cualquier lenguaje con grammar + `locals.scm`):
  rename dentro de scope, extract variable, inline variable, mover archivo.
- **Refactors semánticos delegados** al LSP donde exista (`textDocument/rename`, code
  actions), unificados bajo el mismo modelo de edición y el mismo preview.
- **Chequeos de seguridad**: detección de conflictos y de shadowing; negarse antes que
  romper. Un refactor que no puede garantizar corrección se ofrece marcado como inseguro,
  con la lista de lo que no pudo verificar.

**Aceptación**
- [ ] Rename sobre > 100 sitios en > 20 archivos: preview, aplicar, deshacer — todo atómico.
- [ ] Property test: el código refactorizado vuelve a parsear y su árbol es idéntico al
      original salvo por el cambio buscado.
- [ ] Ningún refactor se aplica sin preview.
- [ ] Los refactors están expuestos por MCP: un agente puede pedir el preview de un rename
      y leer el diff **sin aplicarlo**.

**Riesgo:** refactorizar sin modelo semántico es peligroso. Mitigación: los refactors
universales se limitan a los que un scope léxico sí garantiza; el resto exige LSP o se marca
inseguro y muestra qué no verificó.

---

### M7 · Producto

**Ship:** algo que otra persona puede instalar y usar.

- Empaquetado con `jlink` / `jpackage`: un binario por plataforma, sin JDK preinstalado.
- Performance: presupuestos de la §6 medidos en CI, con regresiones que rompen el build.
- UX de navegación: historial adelante/atrás, breadcrumbs, search everywhere pulido,
  atajos de teclado.
- Documentación: cómo agregar un lenguaje, cómo conectar un agente, formato del índice.

**Aceptación**
- [ ] Instalación limpia en Linux, macOS y Windows desde el artefacto publicado.
- [ ] Presupuestos de performance verificados en CI.
- [ ] Un tercero conecta Claude Code a minide siguiendo solo la documentación.

---

## 6. Presupuestos de performance

Objetivos a validar con benchmarks en CI desde M2. Son **targets propuestos**, no medidas:
el primer trabajo de M2 es confirmar que son realistas y ajustarlos con datos.

| Métrica | Presupuesto |
|---|---|
| Arranque hasta árbol de archivos usable | < 2 s |
| Índice en frío, ~1M LOC | < 60 s |
| Reindexado tras editar un archivo | < 200 ms |
| Reparseo incremental (archivo de 5k líneas) | < 10 ms p95 |
| `find references` sobre índice tibio | < 50 ms p95 |
| Memoria residente con ~1M LOC indexado | < 1 GB |

---

## 7. Riesgos del proyecto

| Riesgo | Impacto | Mitigación |
|---|---|---|
| La navegación sintáctica es demasiado imprecisa para ser útil | Alto | La escalera de precisión la hace explícita; M5 la corrige donde hay LSP. Se mide en M2 contra corpus real. |
| El binding nativo (tree-sitter × 3 plataformas) se vuelve un pantano | Alto | Se resuelve en M1, no al final. Fallback textual si la grammar no carga. |
| "Todo in-house" nos hace escribir infra en vez de producto | Medio | El alcance in-house está acotado en [ADR-0002](docs/adr/0002-java-lts-sin-frameworks.md): JSON, JSON-RPC, índice, FFM binding. Nada más. |
| El re-anclaje de anotaciones no es lo bastante bueno | Medio | Se mide en M4; "huérfana" es un estado válido y visible. |
| Alcance derramado hacia "otro IDE más" | Medio | La tabla de no-goals de la §3 es vinculante. Cambiarla es una decisión, con ADR. |
| Un solo desarrollador, alcance grande | Alto | Hitos que entregan valor por separado: si el proyecto se detiene en M3, lo construido sigue sirviendo. |

---

## 8. Cómo trabajamos

- **TDD**: todo cambio de comportamiento entra por un test que falla primero.
- **Tidy First**: la limpieza estructural va en commits separados de los de comportamiento.
- **Conventional commits**, chicos y semánticos.
- **Branch → PR → CI verde → merge.** Nunca directo a `main`.
- **Las decisiones se registran.** Si una decisión de arquitectura se discute más de una
  vez, es un ADR. Ver [`docs/adr/README.md`](docs/adr/README.md).

---

## 9. Estado actual

Repo vacío: `README.md`, licencia GPL-3.0, `.gitignore` de Java. Sin código, sin toolchain
instalado.

**Próximo paso concreto:** M0 — instalar JDK 25 LTS + Maven, crear el esqueleto
multi-módulo con CI, y llegar a `minide open <dir>` mostrando un árbol de archivos.

---

## 10. Índice de ADRs

| # | Decisión |
|---|---|
| [0001](docs/adr/0001-usar-adrs.md) | Registrar decisiones de arquitectura como ADRs |
| [0002](docs/adr/0002-java-lts-sin-frameworks.md) | Java LTS aburrido, sin frameworks, todo in-house |
| [0003](docs/adr/0003-lenguajes-tree-sitter-mas-lsp.md) | Soporte de lenguajes: tree-sitter + LSP (escalera de precisión) |
| [0004](docs/adr/0004-tree-sitter-via-ffm.md) | Binding a tree-sitter con la FFM API, no JNI |
| [0005](docs/adr/0005-formato-de-indice.md) | Formato de índice propio, en disco y documentado |
| [0006](docs/adr/0006-superficie-para-agentes.md) | Un núcleo JSON-RPC para MCP, RPC local y CLI |
| [0007](docs/adr/0007-anotaciones-locales.md) | Anotaciones locales con anclaje en cascada |
| [0008](docs/adr/0008-sin-integracion-vcs.md) | Sin integración con git ni ningún VCS |
| [0009](docs/adr/0009-motor-de-refactors.md) | Motor de refactors: modelo de edición único |
| [0010](docs/adr/0010-ui-swing.md) | UI en Swing, núcleo headless-first |
