# E0 · Esqueleto que camina

> **Hipótesis:** se puede construir esto en Java plano sin dependencias de runtime sin que
> el costo de la infraestructura in-house se coma el proyecto.
>
> **Falsada si:** llegar a "abrir una carpeta y ver un archivo" cuesta más de unos pocos
> días, o el esqueleto ya necesita algo que no queremos escribir.

**Ship:** `minide open <dir>` abre una ventana con el árbol del proyecto y muestra un archivo.

---

## Módulos que aparecen

Tres, y ni uno más. Los otros llegan con el experimento que los necesita.

```
minide/
├── pom.xml                 parent (packaging pom), Java 25, JUnit 5
├── minide-core/            dominio. NO conoce Swing ni nada de UI.
├── minide-ui/              Swing. Depende de core.
└── minide-app/             punto de composición + entrypoint. Depende de ambos.
```

La dependencia `core → ui` **no existe y no puede existir**
([ADR-0010](../adr/0010-ui-swing.md)). Se verifica con un test, no con buena voluntad.

---

## Diseño: quién es responsable de qué

Antes de "cómo lo implemento", "quién decide esto".

| Objeto | Responsabilidad | Colabora con |
|---|---|---|
| `Workspace` | Conoce la raíz del proyecto y qué archivos lo componen | `IgnoreRules`, `FileScanner` |
| `FileScanner` | Recorre el árbol de directorios y reporta hallazgos a medida que los encuentra | `IgnoreRules` |
| `IgnoreRules` | Decide si una ruta se excluye | — |
| `SourceFile` | Representa un archivo: ruta, tamaño, hash de contenido, cómo leerlo | — |
| `FileContent` | El texto de un archivo, ya decodificado | — |
| `WorkspaceView` (ui) | Muestra el árbol y avisa qué archivo se eligió | `Workspace` |
| `FileViewer` (ui) | Muestra el contenido de un archivo | `FileContent` |

Nota de diseño: `FileScanner` **reporta a medida que encuentra** en vez de devolver una
lista al final. Es lo que permite que la UI muestre el árbol mientras el escaneo sigue
corriendo, que es el criterio de aceptación de los 10k archivos.

---

## Tareas

Cada una es una issue.

### Fundaciones

- [x] **E0-1 · Instalar toolchain y documentarlo.** ✅ OpenJDK **25.0.3** y Maven **3.9.12**
      instalados. Queda pendiente el `CONTRIBUTING.md` con los pasos exactos, que se escribe
      junto con E0-2.
- [ ] **E0-2 · Esqueleto Maven multi-módulo.** Parent + `core`/`ui`/`app`, Java 25, JUnit 5
      como única dependencia de test, `mvn verify` verde con un test trivial.
- [ ] **E0-3 · CI en GitHub Actions.** `mvn verify` en push y en PR. El PR no se mergea sin
      CI verde.
- [ ] **E0-4 · Test de arquitectura.** `minide-core` no depende de `minide-ui` ni de
      `java.awt`/`javax.swing`. Falla el build si alguien lo rompe.

### Dominio

- [ ] **E0-5 · `Workspace` abre un directorio y lista sus archivos.**
- [ ] **E0-6 · `IgnoreRules` excluye según `.gitignore` y `.git/`.** Leer un archivo de
      exclusiones no es integración con VCS ([ADR-0008](../adr/0008-sin-integracion-vcs.md)).
- [ ] **E0-7 · `SourceFile` calcula su hash de contenido.** Es lo que va a permitir confiar
      en el índice en E2, así que entra desde el principio.
- [ ] **E0-8 · `FileContent` lee texto con detección de encoding.** UTF-8 por defecto, BOM,
      y un límite de tamaño por encima del cual el archivo se marca como no-texto.
- [ ] **E0-9 · Escaneo asíncrono e incremental.** `FileScanner` reporta hallazgos a medida
      que aparecen; escanear 10k archivos no bloquea a quien lo pidió.

### UI

- [ ] **E0-10 · Sistema visual base.** Tema claro y oscuro, tipografía monoespaciada, escala
      HiDPI, paleta. Va primero: retrofitear consistencia visual es mucho más caro
      ([ADR-0010](../adr/0010-ui-swing.md)).
- [ ] **E0-11 · Ventana con árbol de archivos.** Se puebla mientras el escaneo corre; el EDT
      nunca se bloquea.
- [ ] **E0-12 · Visor de texto plano.** Elegir un archivo en el árbol muestra su contenido.
      Sin resaltado todavía — eso es E1.

### Entrada

- [ ] **E0-13 · `minide open <dir>`.** Entrypoint en `minide-app`, con manejo de argumentos
      inválidos y directorios que no existen.

---

## Primeros tests que fallan

El orden es el orden de implementación.

```java
// minide-core/src/test/java/.../WorkspaceTest.java
@Test
void un_workspace_vacio_no_tiene_archivos() {
    var workspace = Workspace.open(tempDirWith());          // ningún archivo
    assertThat(workspace.files()).isEmpty();
}

@Test
void un_workspace_lista_los_archivos_de_su_raiz() {
    var workspace = Workspace.open(tempDirWith("App.java", "README.md"));
    assertThat(namesOf(workspace.files())).containsExactlyInAnyOrder("App.java", "README.md");
}

@Test
void un_workspace_no_lista_lo_que_las_reglas_de_exclusion_excluyen() {
    var dir = tempDirWith(".gitignore" /* contiene "target/" */, "target/App.class", "App.java");
    assertThat(namesOf(Workspace.open(dir).files())).containsExactly("App.java");
}

@Test
void un_workspace_nunca_lista_el_directorio_del_vcs() {
    var dir = tempDirWith(".git/config", "App.java");
    assertThat(namesOf(Workspace.open(dir).files())).containsExactly("App.java");
}
```

Zombies cubiertos: **Z**ero (workspace vacío), **O**ne / **M**any (listar), **B**oundaries
(exclusiones, `.git/`), **E**xceptions (directorio inexistente → E0-13), **S**imple (lo
anterior alcanza para E0).

```java
// minide-core/src/test/java/.../ArquitecturaTest.java
@Test
void el_nucleo_no_conoce_la_interfaz_grafica() {
    assertThat(clasesDe("minide-core"))
        .noneMatch(c -> c.importa("javax.swing") || c.importa("java.awt"));
}
```

---

## Aceptación

- [ ] CI verde en push y en PR.
- [ ] `mvn verify` corre la suite completa en menos de 30 s.
- [ ] Abrir un repo de ~10k archivos y navegar el árbol sin que la UI se congele.
- [ ] Cero dependencias de runtime fuera del JDK (verificado en el build).
- [ ] `minide open <dir>` funciona en una máquina limpia siguiendo `CONTRIBUTING.md`.

## Riesgos

Ninguno técnico serio: E0 existe para fijar la disciplina de build, test y arquitectura. El
único riesgo real es **sobre-construir** — inventar módulos, abstracciones o configuración
para necesidades que todavía no aparecieron.
