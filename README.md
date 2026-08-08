# minide

Un IDE para **leer** código —de cualquier lenguaje— pensado para dos lectores a la vez: una
persona y un agente.

Navegar, entender y anotar es el producto; editar y refactorizar es la consecuencia. El
índice que hace posible la navegación se expone como API pública (MCP, RPC local, formato en
disco documentado), así que un agente puede preguntar "quién llama a `X`" en vez de leer el
repo entero.

- **Cualquier lenguaje** desde el día uno: sintaxis universal con tree-sitter, semántica por
  LSP donde haya servidor.
- **Anotaciones locales** ancladas al código, que sobreviven a que el código se mueva.
- **Motor de refactors** con preview y undo atómico.
- **Sin integración con git**, sin compilar, sin debuggear. A propósito.

> Estado: en diseño. Todavía no hay código.
> El plan está en **[ROADMAP.md](ROADMAP.md)**; las decisiones de arquitectura, en
> **[docs/adr/](docs/adr/README.md)**.

## Licencia

GPL-3.0. Ver [LICENSE](LICENSE).
