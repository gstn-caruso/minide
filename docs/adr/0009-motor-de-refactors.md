# 0009 · Motor de refactors: un modelo de edición único, y refactors clasificados por seguridad

- **Estado:** Aceptada
- **Fecha:** 2026-08-07

## Contexto

minide es un IDE de lectura que además tiene que soportar un motor de refactors. Hay una
tensión directa con [ADR-0003](0003-lenguajes-tree-sitter-mas-lsp.md): los refactors de
IntelliJ son buenos porque hay un modelo semántico completo detrás, y nosotros tenemos
semántica solo donde hay language server.

Refactorizar sin garantías es activamente peligroso. Un rename que se aplica a los símbolos
equivocados rompe código en silencio, y quien lo pidió confió en la herramienta. Y sin
integración con VCS ([ADR-0008](0008-sin-integracion-vcs.md)), **el undo de minide es la
única red de contención**: no hay `git checkout .` que nos salve desde adentro.

## Decisión

### 1. Un modelo de edición único

Todo cambio al código —venga de un refactor sintáctico, de un code action del LSP, o de un
agente por MCP— se expresa como un **`WorkspaceEdit`**: un conjunto de reemplazos de rango
sobre uno o más archivos, más renames y creaciones de archivo.

- **Se calcula, se previsualiza, se aplica, se deshace.** Cuatro pasos, siempre los cuatro.
- **La aplicación es atómica**: se validan todos los rangos contra el hash actual de cada
  archivo antes de escribir nada. Si un archivo cambió desde que se calculó el edit, el
  refactor se rechaza entero. No existe el estado "se aplicó a la mitad".
- **Un `WorkspaceEdit` es una unidad de undo.** Deshacer un rename sobre 100 archivos es una
  sola acción.
- **Ningún refactor se aplica sin preview.** Ni desde la UI ni desde la API.

### 2. Refactors clasificados por su garantía

Cada refactor declara qué nivel de precisión necesita
([ADR-0003](0003-lenguajes-tree-sitter-mas-lsp.md)) y qué hace si no lo tiene:

| Clase | Requiere | Ejemplos | Comportamiento |
|---|---|---|---|
| **Universal** | `syntactic` (grammar + `locals.scm`) | rename de un local dentro de su scope, extract variable, inline variable, mover archivo actualizando referencias | Disponible en cualquier lenguaje con grammar. Correcto por construcción: el scope léxico alcanza. |
| **Semántico** | `exact` (language server) | rename de miembro público, change signature, extract method, mover símbolo entre archivos | Se delega al LSP y se traduce a `WorkspaceEdit`. Sin servidor, **no se ofrece**. |
| **Best-effort** | `syntactic` con ambigüedad | rename de un símbolo que cruza archivos sin semántica | Se ofrece **marcado como inseguro**, y el preview lista explícitamente qué no se pudo verificar. Nunca se presenta como seguro. |

**Un refactor que no puede garantizar corrección se niega o se marca. Nunca miente.**

### 3. Verificación

- **Property test** sobre corpus real: aplicar un refactor, volver a parsear, y verificar
  que el árbol resultante es idéntico al original salvo por el cambio buscado. Es el test
  que atrapa los refactors que rompen sintaxis.
- **Detección de conflictos y shadowing** antes de aplicar: si el nombre nuevo ya existe en
  un scope afectado, el refactor se rechaza con el motivo.
- **Undo verificado**: deshacer devuelve los archivos a su hash original, byte por byte.

### 4. Superficie para agentes

`preview_refactor` está en el catálogo MCP inicial
([ADR-0006](0006-superficie-para-agentes.md)); **aplicar no**. Un agente puede pedir el diff
de un rename y razonar sobre él sin tocar el disco. La decisión de exponer la aplicación es
posterior, y necesita su propio ADR.

## Consecuencias

**Bueno**
- Un solo camino de escritura al código: un solo lugar donde validar, previsualizar y
  deshacer, en vez de N refactors con N formas de romper cosas.
- Los refactors universales funcionan en lenguajes que ningún IDE cubre, sin escribir código
  por lenguaje.
- La clasificación hace explícito qué está garantizado y qué no, que es lo mismo que hace la
  escalera de precisión para las consultas.
- Los code actions del LSP entran por el mismo modelo: preview y undo gratis.

**Malo**
- El catálogo de refactors universales es chico y va a decepcionar a quien espere IntelliJ.
  Es la consecuencia directa de [ADR-0003](0003-lenguajes-tree-sitter-mas-lsp.md) y no tiene
  arreglo dentro de este alcance.
- La calidad de los refactors semánticos es la del language server de turno: despareja.
- Validar por hash significa que editar un archivo mientras hay un preview abierto invalida
  el refactor. Es la decisión correcta, pero se puede sentir molesto.

**Pendiente**
- Definir en M6 el catálogo exacto de refactors universales, con la evidencia de qué se
  puede garantizar solo con scopes léxicos por lenguaje.
- Decidir, más adelante y con su ADR, si un agente puede aplicar refactors o solo
  previsualizarlos.

## Alternativas consideradas

- **Refactors solo vía LSP.** Más simple y siempre seguro, pero deja sin nada a los
  lenguajes sin servidor, que son justo los que motivan el enfoque universal.
- **Refactors puramente textuales (buscar y reemplazar mejorado).** Fácil y peligroso: es
  exactamente lo que la clasificación existe para no hacer pasar por refactor.
- **Aplicar sin preview, confiando en el undo.** Más rápido de usar y una mala idea sin VCS
  detrás: la primera vez que el undo falle, alguien pierde trabajo.
