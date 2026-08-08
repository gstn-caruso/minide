# E2 · Índice y navegación

> **Hipótesis:** la navegación **sin tipos** —solo sintaxis y scopes léxicos— es lo bastante
> precisa como para que valga la pena usarla todos los días.
>
> **Falsada si:** sobre un corpus de repos reales, la tasa de falsos positivos de
> `find references` hace que haya que verificar a mano casi siempre.

**Este es el experimento central del proyecto.** Todo lo demás se apoya en su resultado, así
que la medición no es un extra al final: es el entregable.

**Ship:** *minide ya sirve.* Go to definition, find references, búsqueda de símbolos, search
everywhere y full-text sobre todo el proyecto, sin LSP.

---

## Módulos que aparecen

```
minide-index/    formato en disco, indexador, watcher. Depende de core y lang.
minide-query/    motor de consultas. Depende de index.
```

`minide-query` es la **única** implementación de cada consulta. La UI de E2 y las
superficies de E4 son adaptadores finos encima
([ADR-0006](../adr/0006-superficie-para-agentes.md)).

---

## Diseño: quién es responsable de qué

| Objeto | Responsabilidad | Colabora con |
|---|---|---|
| `SymbolExtractor` | Saca definiciones y referencias de un árbol, vía `tags.scm` | `SyntaxQuery`, `LexicalScopes` |
| `IndexWriter` | Escribe registros al índice de forma atómica | `IndexFormat` |
| `IndexReader` | Lee el índice mapeado a memoria | `IndexFormat` |
| `NameIndex` | Encuentra símbolos por nombre, exacto o difuso | `IndexReader` |
| `Indexer` | Decide qué hay que (re)indexar y lo coordina | `Workspace`, `SymbolExtractor`, `IndexWriter` |
| `WorkspaceWatcher` | Avisa qué archivos cambiaron | `Indexer` |
| `QueryEngine` | Contesta las consultas, etiquetando cada respuesta con su precisión | `IndexReader`, `NameIndex` |
| `Precision` | El nivel de confianza de un resultado: `exact` / `syntactic` / `textual` | — |
| `Cancellation` | Permite abandonar una consulta en curso | — |

`Cancellation` no es un detalle: en un IDE, cada tecla tipeada en un buscador invalida la
consulta anterior. Si las consultas no se cancelan, la UI se ahoga. Entra en E2, no después.

---

## Tareas

### Extracción

- [ ] **E2-1 · `SymbolExtractor` con `tags.scm`.** Definiciones y referencias por lenguaje,
      sin código Java específico por lenguaje.
- [ ] **E2-2 · Resolución dentro del scope léxico** usando los `LexicalScopes` de E1: una
      referencia a un local resuelve a su binding, no a un homónimo de otro scope.

### Formato en disco

- [ ] **E2-3 · Implementar el formato de [ADR-0005](../adr/0005-formato-de-indice.md).**
      `manifest.json`, `strings.blob`, `files.tab`, `symbols.tab`, `occurrences.tab`.
- [ ] **E2-4 · Escritura atómica y recuperación.** Temporal + rename, validación al abrir,
      reindexado completo como recuperación siempre disponible.
- [ ] **E2-5 · Elegir la estructura de `names.idx`.** Benchmark trigramas vs. arreglo
      ordenado, y decidir con el número. *(decisión abierta del roadmap)*
- [ ] **E2-6 · Escritura por segmentos y compactación.**
- [ ] **E2-7 · Documentar el formato en `docs/index-format.md`**, con garantías de
      compatibilidad. Es requisito de E4 y compromiso público.

### Indexado

- [ ] **E2-8 · Indexado inicial paralelo**, con presupuesto de ~1M LOC < 60 s.
- [ ] **E2-9 · `WorkspaceWatcher` con `WatchService`** y reindexado incremental < 200 ms.
- [ ] **E2-10 · Persistencia entre sesiones.** Validación por hash de contenido, no por
      mtime: reabrir el proyecto no reindexa.
- [ ] **E2-11 · Detección de renames por hash**, para no perder el trabajo de indexado
      cuando un archivo se mueve. *(y para no huerfanar anotaciones en E5)*

### Consultas

- [ ] **E2-12 · `QueryEngine`: `goToDefinition`, `findReferences`, `searchSymbols`**, cada
      resultado con su `Precision`.
- [ ] **E2-13 · Búsqueda full-text indexada** sobre todo el proyecto.
- [ ] **E2-14 · Cancelación de consultas.** Toda consulta es cancelable; ninguna corre en el
      EDT.
- [ ] **E2-15 · Paginación desde el diseño.** Una consulta que puede devolver 10.000
      resultados devuelve los primeros N y cuántos hay. Lo necesita la UI y lo va a
      necesitar E4.

### UI

- [ ] **E2-16 · Search everywhere**: un solo campo para archivos, símbolos y texto.
- [ ] **E2-17 · Panel de resultados con la precisión visible.** Un resultado `syntactic` se
      ve distinto de uno `exact`. La honestidad sobre la precisión es una decisión de UI,
      no solo de API.
- [ ] **E2-18 · Navegación con historial** adelante/atrás.

### Medición — el entregable que responde la hipótesis

- [ ] **E2-19 · Corpus de repos reales** como fixtures: varios lenguajes, varios tamaños,
      código de verdad y no proyectos de juguete.
- [ ] **E2-20 · Harness de precisión.** Conjunto de consultas con respuesta conocida
      (verificada a mano o contra un LSP) y medición de falsos positivos y negativos de
      `find references` por lenguaje.
- [ ] **E2-21 · Benchmarks en CI** con los presupuestos del roadmap; una regresión rompe el
      build.
- [ ] **E2-22 · Publicar el resultado** en `docs/precision.md` y **decidir a la vista del
      número** si la hipótesis se sostiene.

---

## Primeros tests que fallan

```java
// minide-index/src/test/java/.../SymbolExtractorTest.java
@Test
void un_archivo_sin_simbolos_no_aporta_ninguno() {
    assertThat(extraerDe(JAVA, "// solo un comentario")).isEmpty();
}

@Test
void una_declaracion_de_clase_es_una_definicion() {
    var simbolos = extraerDe(JAVA, "class Foo {}");
    assertThat(simbolos).singleElement()
        .satisfies(s -> { assertThat(s.name()).isEqualTo("Foo");
                          assertThat(s.role()).isEqualTo(DEFINITION); });
}

@Test
void dos_locales_homonimos_en_scopes_distintos_son_simbolos_distintos() {
    var simbolos = extraerDe(JAVA, """
        class Foo {
            void a() { int x = 1; }
            void b() { int x = 2; }
        }
        """);
    assertThat(definicionesLlamadas(simbolos, "x")).hasSize(2);
    assertThat(definicionesLlamadas(simbolos, "x")).map(Symbol::scope).doesNotHaveDuplicates();
}
```

Ese tercer test es el corazón de la hipótesis de E2: es exactamente lo que separa
"navegación sintáctica" de "grep con onda".

```java
// minide-query/src/test/java/.../QueryEngineTest.java
@Test
void toda_respuesta_declara_su_precision() {
    var resultados = engine.findReferences(unSimbolo());
    assertThat(resultados).allSatisfy(r -> assertThat(r.precision()).isNotNull());
}

@Test
void sin_semantica_una_referencia_ambigua_se_reporta_como_sintactica() {
    var resultados = engine.findReferences(unMetodoSobrecargado());
    assertThat(resultados).allMatch(r -> r.precision() == SYNTACTIC);
}

@Test
void una_consulta_cancelada_deja_de_consumir_trabajo() {
    var consulta = engine.searchSymbolsAsync("a");
    consulta.cancel();
    assertThat(consulta).isCancelledWithin(Duration.ofMillis(50));
}
```

```java
// minide-index/src/test/java/.../IndexPersistenceTest.java
@Test
void reabrir_el_indice_no_reindexa_si_el_contenido_no_cambio() {
    indexar(workspace);
    var segundaApertura = Index.open(workspace);
    assertThat(segundaApertura.archivosReindexados()).isZero();
}

@Test
void un_indice_corrupto_se_descarta_y_se_reindexa() {
    corromper(indexDir);
    assertThatCode(() -> Index.open(workspace)).doesNotThrowAnyException();
}
```

---

## Aceptación

- [ ] Índice en frío de ~1M LOC en < 60 s (medido en CI).
- [ ] `find references` p95 < 50 ms sobre índice tibio.
- [ ] Editar un archivo actualiza el índice en < 200 ms.
- [ ] Reiniciar minide y consultar sin reindexar.
- [ ] Toda consulta es cancelable y ninguna corre en el EDT.
- [ ] **Tasa de precisión medida y publicada por lenguaje**, con la decisión sobre la
      hipótesis escrita al lado.

## Riesgos

| Riesgo | Mitigación |
|---|---|
| La precisión sintáctica no alcanza | **Es la hipótesis.** Se mide antes de construir E3 encima |
| Escribimos un motor de almacenamiento con bugs de corrupción | Escritura atómica, validación al abrir, reindexado completo como salida siempre disponible (E2-4) |
| El presupuesto de 1M LOC < 60 s resulta irreal | Los presupuestos son targets a validar: si no dan, se ajustan con datos y se dice |
| El harness de precisión se posterga "para cuando funcione" | E2-19..E2-22 son tareas del experimento, no del final. Sin el número, E2 no está terminado |
