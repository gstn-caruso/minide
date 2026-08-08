# Architecture Decision Records

Decisiones de arquitectura de minide. Una decisión por archivo, numerada y con fecha.

El roadmap que estas decisiones sostienen está en [`../../ROADMAP.md`](../../ROADMAP.md).

## Índice

| # | Decisión | Estado |
|---|---|---|
| [0001](0001-usar-adrs.md) | Registrar decisiones de arquitectura como ADRs | Aceptada |
| [0002](0002-java-lts-sin-frameworks.md) | Java LTS aburrido, sin frameworks, todo in-house | Aceptada |
| [0003](0003-lenguajes-tree-sitter-mas-lsp.md) | Soporte de lenguajes: tree-sitter + LSP | Aceptada |
| [0004](0004-tree-sitter-via-ffm.md) | Binding a tree-sitter con la FFM API, no JNI | Aceptada |
| [0005](0005-formato-de-indice.md) | Formato de índice propio, en disco y documentado | Aceptada |
| [0006](0006-superficie-para-agentes.md) | Un núcleo JSON-RPC para MCP, RPC local y CLI | Aceptada |
| [0007](0007-anotaciones-locales.md) | Anotaciones locales con anclaje en cascada | Aceptada |
| [0008](0008-sin-integracion-vcs.md) | Sin integración con git ni ningún VCS | Aceptada |
| [0009](0009-motor-de-refactors.md) | Motor de refactors: modelo de edición único | Aceptada |
| [0010](0010-ui-swing.md) | UI en Swing, núcleo headless-first | Aceptada |

## Formato

```markdown
# NNNN · Título en imperativo

- **Estado:** Propuesta | Aceptada | Reemplazada por [NNNN](...)
- **Fecha:** YYYY-MM-DD

## Contexto
Qué fuerzas están en juego. Hechos, no opiniones.

## Decisión
Qué decidimos, en voz activa.

## Consecuencias
Lo bueno, lo malo y lo que queda pendiente. Sin barrer nada abajo de la alfombra.

## Alternativas consideradas
Qué más había y por qué no.
```

Un ADR aceptado no se edita: se reemplaza por otro que lo supera. Cambiar de idea es
normal; borrar el rastro no.
