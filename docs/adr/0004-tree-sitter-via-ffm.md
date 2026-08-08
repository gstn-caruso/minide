# 0004 · Binding a tree-sitter con la FFM API, no JNI ni bindings de terceros

- **Estado:** Aceptada
- **Fecha:** 2026-08-07

## Contexto

tree-sitter es una biblioteca C ([ADR-0003](0003-lenguajes-tree-sitter-mas-lsp.md)) y hay
que llamarla desde la JVM. Las opciones son tres: un binding de terceros, JNI propio, o la
Foreign Function & Memory API del JDK (Project Panama, `java.lang.foreign`), estable desde
Java 22 y por lo tanto disponible sin flags en el Java 25 LTS que ya elegimos
([ADR-0002](0002-java-lts-sin-frameworks.md)).

La superficie de C que necesitamos es chica y estable: crear parser, setear lenguaje,
parsear con callback de lectura, caminar el árbol con un `TSTreeCursor`, ejecutar queries,
liberar. Son unas pocas decenas de funciones.

## Decisión

**Binding propio con la FFM API.** Sin JNI, sin código C nuestro, sin dependencia de
binding.

- Los `MethodHandle` de las funciones de C y los `MemoryLayout` de sus structs se definen a
  mano en un módulo `lang` aislado, generados o verificados contra los headers oficiales.
- Toda la memoria nativa vive en `Arena` con scope explícito. Ningún puntero nativo se
  escapa del módulo: la frontera devuelve objetos Java inmutables.
- Los árboles y cursores nativos se manejan con `try`-with-resources sobre el `Arena`, no
  con finalizers ni `Cleaner` como mecanismo primario.
- El resto de minide **no sabe que tree-sitter existe**: ve una interfaz `SyntaxTree` /
  `SyntaxNode` en Java puro.

### Distribución de binarios

- Las bibliotecas nativas (`libtree-sitter` + una por grammar) se compilan en CI y se
  empaquetan por plataforma: `linux-x64`, `linux-aarch64`, `macos-aarch64`, `windows-x64`.
- Se resuelven en runtime desde el paquete; si falta la nativa para la plataforma o la
  grammar no carga, minide degrada a precisión `textual` para ese lenguaje y lo reporta —
  **no se cae**.

## Consecuencias

**Bueno**
- Cero código C propio y cero dependencias Java: coherente con [ADR-0002](0002-java-lts-sin-frameworks.md).
- La FFM da control explícito del ciclo de vida de la memoria, que es exactamente lo que un
  indexador que parsea millones de líneas necesita.
- Sin capa de traducción de terceros entre nosotros y la C API: menos sorpresas de
  performance y de semántica.

**Malo**
- Un bug en el binding es un crash de la JVM, no una excepción. Mitigación: la frontera
  nativa es chica, está aislada en un módulo, y se testea con fixtures y con ejecuciones
  largas para detectar leaks.
- Empaquetar nativas para cuatro plataformas es trabajo real de build. Por eso se hace en
  **M1** y no al final: es el riesgo técnico más subestimable del proyecto.
- La FFM es relativamente nueva; hay menos material sobre casos borde que sobre JNI.

## Alternativas consideradas

- **Binding de terceros (p. ej. `java-tree-sitter` y similares).** Ahorra el trabajo
  inicial, pero suma una dependencia en el camino crítico, con su propio ritmo de releases y
  su propia opinión sobre el ciclo de vida de la memoria. Contradice [ADR-0002](0002-java-lts-sin-frameworks.md).
- **JNI propio.** Requiere escribir y compilar C nuestro, con un toolchain nativo por
  plataforma. Más trabajo y más frágil que FFM, sin ventaja.
- **tree-sitter como proceso externo por stdio.** Aísla los crashes, pero el costo de
  serializar árboles en cada parseo destruye el presupuesto de latencia del reparseo
  incremental.
