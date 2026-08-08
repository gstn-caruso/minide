# Roadmap de minide

> Estado: borrador v2 · 2026-08-07 · branch `docs/roadmap`
> Decisiones de arquitectura: [`docs/adr/`](docs/adr/README.md) · Detalle ejecutable de los
> primeros experimentos: [`docs/milestones/`](docs/milestones/README.md)

---

## 1. Qué es minide

**Un IDE de escritorio, para cualquier lenguaje, adaptado a los tiempos que corren: pensado
desde el arranque para dos lectores a la vez, una persona y un agente.**

Es un editor de texto de verdad, pero con seriedad de IDE — más cerca de IntelliJ que de
VSCode. Esa diferencia es concreta y no es cosmética:

| | Enfoque "editor + plugins" | minide (enfoque IDE) |
|---|---|---|
| Modelo del código | Cada plugin arma el suyo | **Uno solo**, compartido por navegación, refactors y agentes |
| Precisión | Implícita, no se sabe de dónde sale | **Declarada** en cada respuesta (`exact`/`syntactic`/`textual`) |
| Refactors | Buscar y reemplazar con suerte | **Garantizados o marcados como inseguros**, nunca a ciegas |
| Configuración | Infinita, cada uno arma su IDE | **Convenciones fuertes**, poca perilla |
| Agentes | Un plugin más, encima | **Consumidor de primera clase** del mismo núcleo |

Lo que "adaptado a los tiempos que corren" quiere decir en la práctica: el índice que hace
posible la navegación es el mismo que un agente tipo Claude Code necesita para no leer el
repo entero, así que se expone como API pública —MCP, RPC local y formato en disco
documentado— en vez de quedar como detalle interno.

Y el orden de las prioridades: **leer, navegar y anotar primero; editar y refactorizar
después.** No porque editar no importe, sino porque un IDE que entiende el código es la
condición para que editar y refactorizar sean buenos.

---

## 2. Cómo leer este roadmap

minide es un **proyecto de exploración**, no un producto con fecha. No hay v1 ni
compromisos de entrega: hay hipótesis que queremos probar, y cada una se prueba
construyendo lo mínimo que permita falsarla.

Por eso cada etapa está escrita como un **experimento**, con cuatro partes:

- **Hipótesis** — la apuesta, en una frase, formulada de manera que pueda ser falsa.
- **Cómo sabemos que es falsa** — la señal concreta que nos haría abandonar o cambiar el
  rumbo. Sin esto, no es un experimento: es una lista de deseos.
- **Qué construimos** — lo mínimo necesario para tener la respuesta.
- **Ship** — qué se puede hacer con minide al terminar. Todo experimento deja algo usable;
  ninguno es "infraestructura" pura.

**Un experimento puede fallar, y eso es un resultado, no un fracaso.** Si E2 muestra que la
navegación sintáctica es demasiado imprecisa, el proyecto cambia de forma con información
que hoy no tenemos. El orden E0→E8 es el orden en que las hipótesis se vuelven respondibles,
no un cronograma.

---

## 3. Principios

- **Aburrido a propósito.** Java LTS, sin frameworks, sin magia. Si se puede escribir en
  casa en un día, se escribe en casa. ([ADR-0002](docs/adr/0002-java-lts-sin-frameworks.md))
- **Lo más simple que pueda funcionar.** Nada de código para futuros hipotéticos. Tres
  líneas parecidas antes que una abstracción prematura.
- **Convenciones sobre configuración.** Cada opción que se agrega es una decisión que le
  pasamos al usuario porque nosotros no la quisimos tomar.
- **Honestidad sobre la precisión.** Toda respuesta dice de dónde viene. Un agente que no
  sabe cuánto confiar en una respuesta toma peores decisiones que uno que sabe que la
  respuesta es aproximada.
- **Cada experimento deja algo usable.** Si una etapa no cambia lo que se puede hacer con
  minide, está mal cortada.
- **TDD y Tidy First.** Todo cambio de comportamiento entra por un test que falla primero;
  la limpieza estructural va en commits separados.

---

## 4. No-goals (explícitos, y por ahora)

| No-goal | Por qué |
|---|---|
| **Integración con git o cualquier VCS** | Decisión explícita del proyecto. Ver [ADR-0008](docs/adr/0008-sin-integracion-vcs.md). |
| **Compilar, correr o debuggear** | minide no ejecuta el código del usuario. Sin build system, sin run configurations, sin debugger. |
| **Escribir un compilador o type-checker propio** | La semántica precisa se delega a los language servers que ya existen. |
| **Sistema de plugins / marketplace** | No hasta que el núcleo esté estable. Un API de extensión temprano congela decisiones que todavía no tomamos. Es además la diferencia deliberada con el modelo VSCode. |
| **Desarrollo remoto, colaboración en vivo, terminal integrada** | Fuera del foco. |

**Editar sí es un goal.** minide es un editor de texto de verdad: se escribe código en él.
Lo que no es un goal es que la experiencia de edición esté buena *antes* de que la de
lectura lo esté — el editor serio es E8, y la decisión de adelantarlo está abierta (§7).

---

## 5. Arquitectura en una imagen

```mermaid
flowchart TB
    subgraph consumidores["Consumidores"]
        UI["UI Swing<br/>(leer, anotar, editar, refactorizar)"]
        AG["Agentes<br/>(Claude Code vía MCP)"]
        CLI["CLI / scripts<br/>(JSON)"]
    end

    subgraph superficie["Superficie · JSON-RPC 2.0 (ADR-0006)"]
        MCP["Servidor MCP"]
        RPC["RPC local"]
    end

    subgraph nucleo["Núcleo headless"]
        Q["Motor de consultas<br/>(escalera de precisión)"]
        CM["Comprensión<br/>(jerarquías, grafos)"]
        RF["Motor de refactors<br/>(ADR-0009)"]
        AN["Anotaciones y recorridos<br/>(ADR-0007)"]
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
    CM --> Q
    RF --> Q
    Q --> IDX
    Q --> LSP
    AN --> IDX
    IDX --> TS
    TS --> FS
    LSP --> FS
```

La regla que ordena todo: **el núcleo no conoce a la UI.** La UI es un consumidor más del
mismo motor de consultas que consume un agente. Si algo se puede hacer en la UI pero no por
RPC, es un bug de diseño. ([ADR-0010](docs/adr/0010-ui-swing.md))

---

## 6. Experimentos

### E0 · Esqueleto que camina

> **Hipótesis:** se puede construir esto en Java plano sin dependencias de runtime sin que
> el costo de la infraestructura in-house se coma el proyecto.
>
> **Cómo sabemos que es falsa:** llegar a "abrir una carpeta y ver un archivo" cuesta más de
> unos pocos días, o el esqueleto ya necesita algo que no queremos escribir.

**Qué construimos:** toolchain (JDK 25 LTS + Maven), esqueleto multi-módulo, CI, modelo de
workspace mínimo, ventana Swing con árbol y visor de texto plano, sistema visual base
(tema claro/oscuro, tipografía, escala HiDPI).

**Ship:** `minide open <dir>` abre una ventana con el árbol del proyecto y muestra un
archivo.

**Aceptación:** CI verde en push y PR · `mvn verify` < 30 s · abrir un repo de ~10k archivos
sin bloquear la UI · cero dependencias de runtime.

📄 **[Detalle ejecutable →](docs/milestones/e0-esqueleto.md)**

---

### E1 · Sintaxis universal

> **Hipótesis:** con tree-sitter, agregar un lenguaje nuevo cuesta horas y **cero código
> Java** — solo la grammar y sus queries `.scm`.
>
> **Cómo sabemos que es falsa:** algún lenguaje del set inicial requiere código Java
> específico, el reparseo incremental no entra en presupuesto, o empaquetar las nativas para
> cuatro plataformas resulta impracticable.

**Qué construimos:** binding in-house a tree-sitter vía FFM
([ADR-0004](docs/adr/0004-tree-sitter-via-ffm.md)), registro de lenguajes, ejecución de
queries `highlights`/`locals`/`folds`, parseo incremental, empaquetado de nativas por
plataforma.

**Ship:** el visor colorea sintaxis y muestra el outline de un archivo, en cualquier
lenguaje con grammar.

**Aceptación:** 5 lenguajes end-to-end (Java, Python, TypeScript, Go, Markdown) · reparseo
de 5.000 líneas < 10 ms p95 · agregar un lenguaje sin escribir Java · tests de
caracterización por lenguaje.

📄 **[Detalle ejecutable →](docs/milestones/e1-sintaxis.md)**

---

### E2 · Índice y navegación

> **Hipótesis:** la navegación **sin tipos** —solo sintaxis y scopes léxicos— es lo bastante
> precisa como para que valga la pena usarla todos los días.
>
> **Cómo sabemos que es falsa:** sobre un corpus de repos reales, la tasa de falsos
> positivos de `find references` hace que haya que verificar a mano casi siempre. Si eso
> pasa, la apuesta "cualquier lenguaje" se cae y hay que rebalancear todo hacia LSP.

**Este es el experimento central del proyecto.** Todo lo demás se apoya en su resultado.

**Qué construimos:** extracción de símbolos con `tags.scm` + `locals.scm`, índice propio en
disco ([ADR-0005](docs/adr/0005-formato-de-indice.md)), indexado incremental con file
watcher, búsqueda full-text indexada, y el motor de consultas con la escalera de precisión.

**Ship:** *minide ya sirve.* Go to definition, find references, búsqueda de símbolos, search
everywhere y búsqueda full-text sobre todo el proyecto — en cualquier lenguaje con grammar,
sin LSP.

**Aceptación:** índice en frío de ~1M LOC < 60 s · `find references` p95 < 50 ms · edición
reindexada < 200 ms · reiniciar sin reindexar · **tasa de precisión medida y publicada sobre
corpus real** (este es el número que responde la hipótesis).

📄 **[Detalle ejecutable →](docs/milestones/e2-indice.md)**

---

### E3 · Comprensión

> **Hipótesis:** las vistas de segundo orden —quién llama a quién, qué depende de qué, qué
> se rompe si toco esto— construidas sobre un índice **aproximado** siguen siendo útiles
> para entender un repo ajeno.
>
> **Cómo sabemos que es falsa:** a escala real los grafos son ruido ilegible, o el error
> acumulado de la precisión `syntactic` los vuelve engañosos a dos o tres saltos de
> distancia.

Es la razón de ser del producto: leer código no es abrir archivos, es entender cómo se
relacionan. Un IDE que solo hace goto-definition es un editor con índice.

**Qué construimos:** jerarquía de llamadas (callers/callees, navegable a N niveles),
jerarquía de tipos donde el lenguaje la tenga, grafo de dependencias entre archivos y
módulos, consulta de alcance ("si cambio esto, qué queda adentro del radio"), y vistas de
archivo ("a quién uso / quién me usa").

**Ship:** abrir un repo desconocido y contestar en minutos qué hace, por dónde entra la
ejecución y qué toca un cambio.

**Aceptación:** jerarquía de llamadas a 3 niveles sobre repo real, con precisión declarada
en cada arista · el grafo de dependencias de un repo de 1.000 archivos se navega sin
volverse ilegible · las consultas de comprensión están en el motor, no en la UI (verificado
por test, para que E4 las exponga gratis).

---

### E4 · Superficie para agentes

> **Hipótesis:** un agente resuelve tareas de comprensión de código **con menos tokens y
> mejor precisión** usando minide que leyendo archivos.
>
> **Cómo sabemos que es falsa:** el benchmark no muestra mejora, o el agente usa mal las
> herramientas (pide demasiado, o no las usa). Si falla, la apuesta de "índice como API
> pública" se cae y minide vuelve a ser un IDE para humanos.

**Qué construimos:** núcleo JSON-RPC 2.0 propio, servidor MCP sobre stdio, RPC local, CLI
con salida JSON, y `docs/index-format.md` ([ADR-0006](docs/adr/0006-superficie-para-agentes.md)).
El catálogo MCP incluye las consultas de E2 **y las de comprensión de E3**, que es donde
está el ahorro grande de tokens: una jerarquía de llamadas en una llamada, contra veinte
archivos leídos.

**Ship:** Claude Code se conecta a minide y contesta "¿quién llama a `X`?" sin leer el repo.

**Aceptación:** **benchmark reproducible** de tareas de comprensión, midiendo tokens y
aciertos contra la línea de base de leer archivos · las cuatro superficies comparten el
mismo motor sin lógica duplicada (verificado por test) · toda respuesta acotada, paginada y
con su nivel de precisión.

---

### E5 · Anotaciones y recorridos

> **Hipótesis:** se puede anclar notas a código que se mueve, **sin VCS**, con una tasa de
> acierto lo bastante alta como para confiar en ellas.
>
> **Cómo sabemos que es falsa:** la tasa de re-anclaje correcto sobre el corpus de
> transformaciones es baja, o los falsos anclajes (nota apuntando a otro lado) aparecen lo
> suficiente como para desconfiar del sistema entero.

**Qué construimos:** anotaciones con anclaje en cascada
([ADR-0007](docs/adr/0007-anotaciones-locales.md)), estado "huérfana" de primera clase,
búsqueda por tags, exposición vía MCP, y **code tours**: secuencias ordenadas de
anotaciones que arman un recorrido explicado por el código ("cómo funciona el login", "por
dónde entra un request"). Un tour es documentación que vive pegada al código y que un agente
puede leer como contexto.

**Ship:** anotar cualquier rango, ver las notas en el margen, armar recorridos, y que todo
sobreviva a que el código se mueva.

**Aceptación:** corpus de anotaciones × transformaciones (reformatear, mover, renombrar,
insertar arriba, borrar) con **tasa de re-anclaje medida y publicada** · ninguna anotación
se pierde ni se re-ancla en silencio · tours exportables como texto legible.

---

### E6 · Semántica (LSP)

> **Hipótesis:** integrar language servers mejora **significativamente** sobre la línea de
> base sintáctica, y esa mejora justifica su costo operativo (arranque lento, memoria,
> crashes, calidad despareja).
>
> **Cómo sabemos que es falsa:** la mejora medida contra E2 es marginal en la mayoría de los
> lenguajes, o el costo operativo degrada la experiencia más de lo que la precisión la
> mejora.

**Qué construimos:** cliente LSP in-house sobre el mismo núcleo JSON-RPC de E4, ciclo de
vida de servidores con aislamiento de crashes, y fusión con la capa sintáctica — el LSP
**mejora** la respuesta, nunca es requisito.

**Ship:** en los lenguajes con servidor, las respuestas suben de `syntactic` a `exact`.

**Aceptación:** 3 servidores integrados (`jdtls`, `pyright`, `gopls`) · **comparación medida
de precisión LSP vs. sintáctica** sobre el corpus de E2 · matar el servidor degrada a
`syntactic` sin romper nada · el arranque no espera a ningún servidor.

---

### E7 · Refactors

> **Hipótesis:** existe un conjunto **útil** de refactors que se pueden garantizar solo con
> scopes léxicos, y por lo tanto funcionan en cualquier lenguaje con grammar.
>
> **Cómo sabemos que es falsa:** el conjunto garantizable resulta trivial (renombrar
> variables locales y poco más), y todo lo que la gente realmente quiere necesita semántica.
> Sería un resultado valioso: significa que los refactors son una feature de los lenguajes
> con LSP, no una universal.

**Qué construimos:** modelo de edición único (`WorkspaceEdit` con preview, aplicación
atómica y undo), refactors universales, delegación al LSP donde exista, y clasificación por
garantía ([ADR-0009](docs/adr/0009-motor-de-refactors.md)).

**Ship:** renombrar en todo el proyecto con preview y undo atómico; extract/inline de
variables; mover archivos actualizando referencias.

**Aceptación:** rename sobre >100 sitios en >20 archivos, atómico y reversible · property
test: el código refactorizado reparsea y su árbol es idéntico salvo por el cambio buscado ·
ningún refactor sin preview · `preview_refactor` expuesto por MCP (previsualizar sí, aplicar
todavía no).

---

### E8 · Editor serio

> **Hipótesis:** se puede escribir en Swing un componente de edición de código que se sienta
> moderno y sostenga archivos grandes sin dependencias externas.
>
> **Cómo sabemos que es falsa:** el rendimiento de renderizado o la calidad tipográfica no
> llegan, y hay que revisar [ADR-0010](docs/adr/0010-ui-swing.md).

**Qué construimos:** componente de editor propio (renderizado por viewport, modelo de
documento alimentado por el parseo incremental, selección múltiple, undo, margen de
anotaciones), UX de navegación (historial, breadcrumbs, atajos), empaquetado con
`jlink`/`jpackage`, y los presupuestos de performance verificados en CI.

**Ship:** algo que otra persona instala y usa como editor.

**Aceptación:** instalación limpia en Linux, macOS y Windows · presupuestos verificados en
CI con regresiones que rompen el build · un tercero conecta Claude Code siguiendo solo la
documentación.

---

## 7. Decisiones abiertas

Deliberadamente sin resolver. Cada una se cierra con datos o con un ADR, no con intuición.

| Decisión | Cuándo se resuelve | Qué la resuelve |
|---|---|---|
| **¿UI o agentes primero?** E4 se puede adelantar a inmediatamente después de E2, con poco costo: ambos consumen el mismo motor. | Al cerrar E2 | Si E2 sale bien, adelantar E4 da feedback real más rápido y evita construir UI que después se tira. |
| **¿Cuándo se construye el editor de verdad?** E8 es el lugar por defecto, pero si minide se vuelve el editor diario antes, se adelanta. | Cuando duela editar en otro lado | Uso propio. |
| **¿Un agente puede *aplicar* refactors, o solo previsualizarlos?** | Después de E7 | ADR propio. Hoy: solo preview. |
| **¿`names.idx` con trigramas o arreglo ordenado?** | E2 | Benchmark. |
| **¿Exportar el índice a SCIP para interoperar?** | E4 | Si aparece un consumidor real. |
| **¿Los docs van en español o en inglés?** | Antes de hacer público el repo | Si el proyecto busca contribuciones externas, inglés. |

---

## 8. Presupuestos de performance

Objetivos a validar con benchmarks en CI desde E2. Son **targets propuestos**, no medidas:
el primer trabajo de E2 es confirmar que son realistas y ajustarlos con datos.

| Métrica | Presupuesto |
|---|---|
| Arranque hasta árbol de archivos usable | < 2 s |
| Índice en frío, ~1M LOC | < 60 s |
| Reindexado tras editar un archivo | < 200 ms |
| Reparseo incremental (archivo de 5k líneas) | < 10 ms p95 |
| `find references` sobre índice tibio | < 50 ms p95 |
| Memoria residente con ~1M LOC indexado | < 1 GB |

---

## 9. Riesgos

| Riesgo | Impacto | Mitigación |
|---|---|---|
| La navegación sintáctica es demasiado imprecisa | Alto | Es la hipótesis de E2 y se mide antes de construir encima. La escalera de precisión la hace explícita; E6 la corrige donde hay LSP. |
| El binding nativo (tree-sitter × 4 plataformas) se vuelve un pantano | Alto | Se resuelve en E1, no al final. Fallback textual si la grammar no carga. |
| "Todo in-house" nos hace escribir infra en vez de producto | Medio | Alcance acotado en [ADR-0002](docs/adr/0002-java-lts-sin-frameworks.md). Es la hipótesis de E0. |
| Los grafos de comprensión son ruido a escala real | Medio | Hipótesis de E3, medida sobre repos reales antes de invertir en UI. |
| El re-anclaje de anotaciones no alcanza | Medio | Hipótesis de E5. "Huérfana" es un estado válido y visible. |
| Alcance derramado hacia "otro IDE más" | Medio | La tabla de no-goals es vinculante. Cambiarla es una decisión, con ADR. |
| Un solo desarrollador, alcance grande | Alto | Experimentos independientes: si el proyecto se detiene en E4, lo construido sigue sirviendo. |

---

## 10. Cómo trabajamos

- **TDD**: todo cambio de comportamiento entra por un test que falla primero.
- **Tidy First**: la limpieza estructural va en commits separados de los de comportamiento.
- **Conventional commits**, chicos y semánticos.
- **Branch → PR → CI verde → merge.** Nunca directo a `main`.
- **Las tareas viven como issues de GitHub**, agrupadas por experimento. El detalle
  ejecutable de cada experimento está en [`docs/milestones/`](docs/milestones/README.md).
- **Las decisiones se registran.** Si una decisión de arquitectura se discute más de una
  vez, es un ADR.

---

## 11. Estado actual

Repo sin código: `README.md`, licencia GPL-3.0, `.gitignore` de Java. Toolchain ya instalado
en la máquina de desarrollo: **OpenJDK 25.0.3** y **Maven 3.9.12** (E0-1 ✅).

**Próximo paso concreto:** E0-2 — esqueleto Maven multi-módulo (`core`/`ui`/`app`) con
JUnit 5, camino a `minide open <dir>`.
Las tareas están desglosadas en [`docs/milestones/e0-esqueleto.md`](docs/milestones/e0-esqueleto.md).

---

## 12. Índice de ADRs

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
