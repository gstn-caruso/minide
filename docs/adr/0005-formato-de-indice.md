# 0005 · Formato de índice propio, en disco y documentado

- **Estado:** Aceptada
- **Fecha:** 2026-08-07

## Contexto

El índice es el corazón de minide: lo consultan la UI, los agentes por MCP, el CLI y el
motor de refactors. Tres requisitos lo condicionan:

1. **Persistente.** Reabrir el proyecto no puede costar un reindexado completo.
2. **Incremental.** Editar un archivo actualiza solo ese archivo.
3. **Legible por terceros.** El usuario pidió explícitamente que el índice en disco sea un
   formato documentado, para que cualquier herramienta lo lea sin un proceso de minide
   corriendo.

Además arrastra los presupuestos del roadmap: ~1M LOC indexadas en < 60 s, consultas
tibias p95 < 50 ms, < 1 GB residentes.

## Decisión

**Formato propio, columnar, mapeado a memoria, versionado y documentado en
`docs/index-format.md`.**

Vive en `.minide/index/` en la raíz del workspace:

```
.minide/
  index/
    manifest.json      versión del formato, id del workspace, versiones de grammars
    strings.blob       todas las cadenas, concatenadas; se referencian por (offset, len)
    files.tab          id, path→strings, tamaño, mtime, hash de contenido, lenguaje
    symbols.tab        id, file_id, name→strings, kind, rango, símbolo contenedor
    occurrences.tab    symbol_id | name_id, file_id, rango, rol (def/ref), precisión
    names.idx          índice de nombres para búsqueda exacta y difusa
```

Reglas del formato:

- **Registros de ancho fijo** en los `.tab`, con las cadenas afuera en `strings.blob`.
  Permite `mmap` y acceso por índice sin deserializar, y hace el formato trivial de leer
  desde otro lenguaje.
- **Escritura por segmentos**: reindexar un archivo escribe registros nuevos y tumba los
  viejos; una compactación periódica recupera espacio. Nunca se reescribe el índice entero.
- **`manifest.json` versiona el formato.** Si la versión no coincide con la que entiende el
  binario, se reindexa desde cero. Los cambios de formato son un ADR.
- **El hash de contenido manda**, no el mtime: es lo que permite confiar en el índice
  después de un `checkout` o un `touch`.
- **La precisión viaja en el índice** ([ADR-0003](0003-lenguajes-tree-sitter-mas-lsp.md)):
  cada ocurrencia sabe si es `syntactic` o `textual`. Los resultados `exact` vienen del
  language server en vivo y no se persisten.
- **`.minide/` se ignora en git** y no se comparte: es caché reconstruible, no fuente de
  verdad. Perderlo cuesta un reindexado, nada más.

## Consecuencias

**Bueno**
- Cumple el pedido de formato documentado sin sumar dependencias.
- `mmap` sobre registros de ancho fijo mantiene el uso de heap bajo con índices grandes:
  las páginas las administra el sistema operativo.
- Simple de inspeccionar y de debuggear: se puede leer con un script de veinte líneas.
- Los cambios de esquema son explícitos y versionados, no accidentales.

**Malo**
- Escribimos un motor de almacenamiento. Es la pieza in-house más cara de
  [ADR-0002](0002-java-lts-sin-frameworks.md) y donde más fácil se cuelan bugs de
  corrupción. Mitigación: escritura atómica (archivo temporal + rename), validación al
  abrir, y reindexado completo como recuperación siempre disponible.
- Sin transacciones ni consultas ad-hoc: cada consulta nueva puede requerir un índice nuevo.
- La compactación es un mecanismo más que mantener.

**Pendiente**
- Elegir la estructura de `names.idx` (trigramas vs. arreglo ordenado con búsqueda binaria).
  Se decide en M2 con benchmarks, no antes.
- Evaluar en M3 si conviene **exportar** a un formato estándar como SCIP para
  interoperabilidad, sin adoptarlo como formato nativo.

## Alternativas consideradas

- **SQLite.** Maduro, transaccional, consultable. Pero es una dependencia nativa más (con su
  binding), y el modelo relacional no gana nada sobre acceso posicional para nuestras
  consultas. Contradice [ADR-0002](0002-java-lts-sin-frameworks.md).
- **Serializar objetos Java / JSON.** Simple de escribir, imposible de mantener en
  presupuesto: deserializar el índice entero al abrir viola tanto el arranque como la
  memoria.
- **SCIP o LSIF como formato nativo.** Estándares reales y bien pensados, pero diseñados
  para *publicar* índices, no para actualizarlos incrementalmente en cada tecla. Mejor
  candidato como formato de exportación.
- **Índice solo en memoria.** Elimina toda esta complejidad y viola el requisito 1.
