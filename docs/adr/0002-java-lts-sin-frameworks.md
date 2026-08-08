# 0002 · Java LTS aburrido, sin frameworks, todo in-house

- **Estado:** Aceptada
- **Fecha:** 2026-08-07

## Contexto

minide es un proyecto de largo aliento, con poca gente y sin deadline. En ese contexto, el
costo dominante no es escribir código: es mantenerlo, entenderlo un año después y no quedar
atrapado en la agenda de terceros. Cada dependencia es una decisión que alguien más va a
tomar por nosotros más adelante — su ciclo de releases, sus breaking changes, sus
vulnerabilidades, su licencia.

El `.gitignore` inicial del repo ya apunta a la JVM.

## Decisión

**Java LTS, plano y aburrido, y todo lo que se pueda escribir en casa se escribe en casa.**

- **Lenguaje y runtime:** Java 25 (LTS). Java simple: clases, records, sealed interfaces,
  pattern matching. Sin generación de bytecode, sin reflection mágica, sin agentes de
  instrumentación.
- **Sin frameworks.** Nada de inyección de dependencias, ORM, servidor de aplicaciones ni
  capas de abstracción de terceros. Los objetos se construyen con `new` en un punto de
  composición explícito.
- **Build:** Maven, layout estándar, multi-módulo. La elección aburrida.
- **Única dependencia de test:** JUnit 5.
- **Cero dependencias de runtime en el classpath.**

### Qué escribimos in-house

Alcance **acotado y cerrado** — esta lista es el techo, no un piso:

| Componente | Tamaño esperado | Por qué en casa |
|---|---|---|
| Parser/serializador JSON | chico | El JDK no trae uno. Necesitamos un subconjunto, no una librería general. |
| Núcleo JSON-RPC 2.0 | chico | Lo usan MCP, LSP y el RPC local. Un solo código para los tres ([ADR-0006](0006-superficie-para-agentes.md)). |
| Cliente LSP | mediano | Es JSON-RPC + ciclo de vida. Evita atarse a LSP4J y su modelo de objetos. |
| Servidor MCP | chico | Ídem: es JSON-RPC con un handshake y un catálogo de herramientas. |
| Formato de índice | mediano | Es el corazón del producto ([ADR-0005](0005-formato-de-indice.md)). |
| Binding a tree-sitter | chico | Vía FFM del JDK ([ADR-0004](0004-tree-sitter-via-ffm.md)). |

### Qué no escribimos in-house

- **tree-sitter** (biblioteca C) y sus **grammars**. Escribir parsers incrementales para
  N lenguajes contradice el objetivo de "cualquier lenguaje". Es una dependencia nativa,
  no un framework: entra por una superficie chica y bien definida.
- **Los language servers.** Corren como procesos separados y son opcionales
  ([ADR-0003](0003-lenguajes-tree-sitter-mas-lsp.md)).

## Consecuencias

**Bueno**
- Se puede leer entero. Para un proyecto cuya tesis es "leer código", importa.
- Empaquetado trivial: `jlink` sobre un árbol sin dependencias transitivas.
- Sin superficie de supply chain, sin upgrades forzados, sin conflictos de versiones.
- Arranque rápido y footprint chico, que es lo que un IDE necesita.

**Malo**
- Escribimos infraestructura que ya existe. Hay un costo real en tiempo, y el riesgo de que
  el proyecto se convierta en "escribir un parser JSON" en vez de en un IDE. La tabla de
  arriba existe para acotar eso: si aparece un candidato in-house fuera de esa lista, se
  discute con un ADR nuevo.
- Swing y Java plano no son el camino más rápido a una UI moderna
  ([ADR-0010](0010-ui-swing.md)).
- Cada pieza in-house es menos madura que su equivalente de la industria en casos borde.

**Pendiente**
- **Licencias.** minide es GPL-3.0. tree-sitter es MIT (compatible), pero cada grammar
  tiene su propia licencia: verificar una por una antes de distribuirlas en el paquete
  (M1). Los language servers corren como procesos separados y se comunican por stdio, así
  que no linkean con minide y su licencia no nos afecta.

## Alternativas consideradas

- **Kotlin.** Mejor lenguaje en varios ejes, pero suma un compilador y su ciclo de
  releases a la base. Contradice "aburrido".
- **Rust.** Mejor fit para indexado y binding nativo, peor ecosistema de UI de escritorio y
  más costo por cada línea escrita.
- **Un framework de DI y unas cuantas librerías.** Más rápido al principio, más caro a los
  dos años. Para un proyecto sin deadline, el trade-off se invierte.
