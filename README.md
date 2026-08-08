# minide

**Un IDE de escritorio, para cualquier lenguaje, pensado desde el arranque para dos lectores
a la vez: una persona y un agente.**

Es un editor de texto de verdad, pero con seriedad de IDE — más cerca de IntelliJ que de
VSCode: un solo modelo del código compartido por navegación, refactors y agentes, en vez de
un plugin distinto armando el suyo. Y el orden de prioridades es leer, navegar y anotar
primero; editar y refactorizar después.

Lo que lo hace de esta época: el índice que hace posible la navegación es el mismo que un
agente tipo Claude Code necesita para no leer el repo entero, así que se expone como API
pública —MCP, RPC local y formato en disco documentado— en vez de quedar como detalle
interno.

- **Cualquier lenguaje** desde el día uno: sintaxis universal con tree-sitter, semántica por
  LSP donde haya servidor.
- **Honestidad sobre la precisión:** toda respuesta dice si es `exact`, `syntactic` o
  `textual`.
- **Comprensión, no solo goto-definition:** jerarquías de llamadas, grafos de dependencias,
  alcance de un cambio.
- **Anotaciones y recorridos** anclados al código, que sobreviven a que el código se mueva.
- **Motor de refactors** con preview y undo atómico.
- **Sin integración con git**, sin compilar, sin debuggear. A propósito.

> **Estado: proyecto de exploración, todavía sin código.**
> No hay v1 ni fechas: hay hipótesis, y cada una se prueba construyendo lo mínimo que
> permita falsarla.

## Documentación

| | |
|---|---|
| **[ROADMAP.md](ROADMAP.md)** | Visión, no-goals y los experimentos E0-E8 con sus hipótesis |
| **[docs/milestones/](docs/milestones/README.md)** | Detalle ejecutable de los experimentos que están por empezar |
| **[docs/adr/](docs/adr/README.md)** | Decisiones de arquitectura y por qué se tomaron |

## Licencia

GPL-3.0. Ver [LICENSE](LICENSE).
