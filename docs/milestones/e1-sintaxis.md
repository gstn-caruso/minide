# E1 · Sintaxis universal

> **Hipótesis:** con tree-sitter, agregar un lenguaje nuevo cuesta horas y **cero código
> Java** — solo la grammar y sus queries `.scm`.
>
> **Falsada si:** algún lenguaje del set inicial requiere código Java específico, el
> reparseo incremental no entra en presupuesto, o empaquetar las nativas para cuatro
> plataformas resulta impracticable.

**Ship:** el visor colorea sintaxis y muestra el outline de un archivo, en cualquier
lenguaje con grammar.

---

## Módulo que aparece

```
minide-lang/     binding a tree-sitter + registro de lenguajes. Depende de core.
```

**Nadie fuera de `minide-lang` sabe que tree-sitter existe.** La frontera expone
`SyntaxTree` / `SyntaxNode` en Java puro, sin punteros, sin `MemorySegment`, sin `Arena`
([ADR-0004](../adr/0004-tree-sitter-via-ffm.md)). Si un tipo de `java.lang.foreign` se
escapa del módulo, es un bug.

---

## Diseño: quién es responsable de qué

| Objeto | Responsabilidad | Colabora con |
|---|---|---|
| `LanguageRegistry` | Decide qué lenguaje corresponde a un archivo | `Language` |
| `Language` | Conoce su grammar y sus queries `.scm`; sabe cargarse perezosamente | `NativeGrammar` |
| `NativeLibraries` | Resuelve y carga la nativa correcta para esta plataforma | — |
| `Parser` | Convierte texto en un `SyntaxTree`, y reparsea una edición | `NativeGrammar` |
| `SyntaxTree` | El árbol de un archivo; sabe navegarse y reparsearse tras una edición | `SyntaxNode` |
| `SyntaxQuery` | Ejecuta una query `.scm` sobre un árbol y reporta capturas | `SyntaxTree` |
| `Highlighter` | Traduce capturas de `highlights.scm` a tramos de color | `SyntaxQuery` |
| `Outline` | Traduce el árbol a la estructura navegable del archivo | `SyntaxTree` |
| `LexicalScopes` | Traduce capturas de `locals.scm` a scopes y bindings | `SyntaxQuery` |

`LexicalScopes` no se usa en E1 más que para tests: existe porque es el insumo de E2, y
construirlo acá mantiene E2 enfocado en el índice.

---

## Tareas

### Nativas y binding

- [ ] **E1-1 · Compilar `libtree-sitter` y las grammars en CI** para `linux-x64`,
      `linux-aarch64`, `macos-aarch64` y `windows-x64`, y publicarlas como artefactos.
      *Se hace primero, no último: es el riesgo más subestimable del proyecto.*
- [ ] **E1-2 · Auditar la licencia de cada grammar** antes de distribuirla. minide es
      GPL-3.0 ([ADR-0002](../adr/0002-java-lts-sin-frameworks.md)).
- [ ] **E1-3 · Binding FFM del ciclo de vida del parser.** `ts_parser_new`,
      `ts_parser_set_language`, `ts_parser_parse`, `ts_parser_delete`, con `Arena` de scope
      explícito y sin punteros escapando del módulo.
- [ ] **E1-4 · `SyntaxTree` / `SyntaxNode` en Java puro** sobre `TSTreeCursor`, con
      `try`-with-resources sobre el `Arena`.
- [ ] **E1-5 · `NativeLibraries` resuelve la nativa de la plataforma**, con error claro y
      accionable si falta.
- [ ] **E1-6 · Detección de leaks.** Test de larga duración que parsea miles de archivos y
      verifica que la memoria nativa se libera.

### Lenguajes

- [ ] **E1-7 · `LanguageRegistry` mapea extensión a lenguaje**, con carga perezosa de la
      grammar.
- [ ] **E1-8 · Ejecución de queries `.scm`** (`ts_query_new` + cursor de matches) expuesta
      como `SyntaxQuery`.
- [ ] **E1-9 · Set inicial de 5 lenguajes**: Java, Python, TypeScript, Go, Markdown, cada
      uno con su grammar y sus `.scm`. **Si alguno necesita código Java, la hipótesis de E1
      es falsa** — anotarlo, no parchearlo en silencio.
- [ ] **E1-10 · Documentar cómo agregar un lenguaje.** La prueba de la hipótesis es que
      alguien lo haga siguiendo solo el documento.

### Features

- [ ] **E1-11 · Resaltado desde `highlights.scm`**, aplicado al visor de E0.
- [ ] **E1-12 · Outline del archivo** desde el árbol, navegable.
- [ ] **E1-13 · Plegado desde `folds.scm`.**
- [ ] **E1-14 · Scopes léxicos desde `locals.scm`** (insumo de E2).
- [ ] **E1-15 · Parseo incremental.** `ts_tree_edit` + reparse, con benchmark: 5.000 líneas
      en < 10 ms p95.

### Robustez

- [ ] **E1-16 · Degradación sin crash.** Grammar ausente, nativa faltante o archivo con
      sintaxis rota → el archivo se muestra como texto plano con precisión `textual`, y se
      reporta. minide nunca se cae por un lenguaje.
- [ ] **E1-17 · Tests de caracterización por lenguaje.** Fixture + árbol esperado, para
      detectar cuándo un cambio de versión de grammar rompe algo.

---

## Primeros tests que fallan

```java
// minide-lang/src/test/java/.../ParserTest.java
@Test
void un_archivo_vacio_produce_un_arbol_sin_hijos() {
    try (var tree = parserFor(JAVA).parse("")) {
        assertThat(tree.root().children()).isEmpty();
    }
}

@Test
void una_clase_java_produce_un_nodo_de_declaracion_de_clase() {
    try (var tree = parserFor(JAVA).parse("class Foo {}")) {
        assertThat(tree.root().firstChild().type()).isEqualTo("class_declaration");
    }
}

@Test
void un_archivo_con_sintaxis_rota_produce_un_arbol_con_errores_pero_no_falla() {
    try (var tree = parserFor(JAVA).parse("class Foo {")) {
        assertThat(tree.hasErrors()).isTrue();
        assertThat(tree.root()).isNotNull();            // nunca null, nunca excepción
    }
}

@Test
void reparsear_una_edicion_no_reparsea_el_archivo_entero() {
    try (var tree = parserFor(JAVA).parse(archivoDe5000Lineas())) {
        var reparsed = tree.reparse(edicionEnLaUltimaLinea());
        assertThat(reparsed.reusedNodes()).isGreaterThan(0);
    }
}
```

```java
// minide-lang/src/test/java/.../LanguageRegistryTest.java
@Test
void un_archivo_sin_grammar_conocida_se_trata_como_texto_plano() {
    assertThat(registry.languageFor(Path.of("notas.xyz"))).isEqualTo(Language.PLAIN_TEXT);
}
```

Ese último test es el que garantiza E1-16: el caso "no sé qué es esto" es un caso normal, no
un error.

---

## Aceptación

- [ ] 5 lenguajes end-to-end: resaltado + outline + plegado.
- [ ] Reparseo incremental de 5.000 líneas < 10 ms p95, medido en CI.
- [ ] **Agregar un sexto lenguaje sin escribir una línea de Java** — la prueba de la
      hipótesis.
- [ ] Nativas empaquetadas y funcionando en las cuatro plataformas.
- [ ] Ninguna clase de `java.lang.foreign` visible fuera de `minide-lang` (test).
- [ ] Tests de caracterización por lenguaje en CI.

## Riesgos

| Riesgo | Mitigación |
|---|---|
| Un bug en el binding FFM es un crash de la JVM, no una excepción | Frontera nativa chica y aislada, tests de leaks (E1-6), ejecuciones largas sobre corpus real |
| Empaquetar nativas para 4 plataformas se vuelve un pantano | E1-1 va primero. Si a las dos semanas sigue trabado, es señal de replantear |
| Las grammars tienen licencias incompatibles con GPL-3 | E1-2, antes de distribuir nada |
| Alguna grammar necesita código Java | **Es la falsación de la hipótesis.** Anotarlo explícitamente y decidir con eso a la vista |
