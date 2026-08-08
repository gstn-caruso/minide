# 0006 · Un núcleo JSON-RPC para MCP, RPC local y CLI

- **Estado:** Aceptada
- **Fecha:** 2026-08-07

## Contexto

El índice de minide tiene que ser consumible de cuatro maneras: por la UI, por un agente
tipo Claude Code, por scripts, y por herramientas ajenas leyendo el disco. El usuario pidió
las cuatro.

Hay una coincidencia que conviene aprovechar: **MCP y LSP hablan el mismo protocolo base**,
JSON-RPC 2.0. Uno sobre stdio o HTTP; el otro sobre stdio con headers `Content-Length`. Y el
RPC local que necesitamos para que varios clientes hablen con un minide corriendo puede ser
JSON-RPC también.

El riesgo obvio: cuatro superficies, cuatro implementaciones divergentes de las mismas
consultas, tres de ellas siempre un poco desactualizadas.

## Decisión

**Un solo núcleo JSON-RPC 2.0 in-house, y un solo motor de consultas debajo de todas las
superficies.**

```
UI  ──────────────────────────┐
Agente ── MCP (stdio) ────┐   │
Script ── CLI (JSON) ─────┤   │
Cliente ─ RPC local ──────┤   │
                          ▼   ▼
                   Motor de consultas
                          │
                       Índice ── Clientes LSP (JSON-RPC, el mismo núcleo)
```

- **El motor de consultas es la única implementación.** Las superficies son adaptadores
  finos: traducen nombres y formas, no lógica. Un test verifica que no haya lógica de
  consulta fuera del motor.
- **La UI no tiene atajos.** Todo lo que la UI puede hacer, se puede pedir por RPC. Si algo
  solo se puede hacer desde la UI, es un bug de diseño.
- **El mismo núcleo JSON-RPC sirve de cliente** para hablar LSP
  ([ADR-0003](0003-lenguajes-tree-sitter-mas-lsp.md)) y **de servidor** para MCP y RPC local.

### Herramientas MCP (catálogo inicial de M3)

| Herramienta | Devuelve |
|---|---|
| `search_symbols` | Símbolos por nombre/kind, con archivo y rango |
| `goto_definition` | Definición(es) de un símbolo en una posición |
| `find_references` | Ocurrencias, con su rol (def/ref) |
| `outline_file` | Estructura de un archivo sin leer su contenido |
| `read_range` | Un rango exacto de un archivo, para leer solo lo necesario |
| `list_annotations` | Notas locales del proyecto ([ADR-0007](0007-anotaciones-locales.md)) |
| `preview_refactor` | Diff de un refactor **sin aplicarlo** ([ADR-0009](0009-motor-de-refactors.md)) |

Reglas del catálogo:

- **Toda respuesta incluye su nivel de precisión** (`exact` / `syntactic` / `textual`).
- **Toda respuesta es acotada y paginada.** Una herramienta que puede devolver 10.000
  resultados devuelve los primeros N y cuántos hay. El presupuesto de tokens del agente es
  un requisito de diseño, no un detalle.
- **Las herramientas son de lectura por defecto.** `preview_refactor` no escribe; aplicar
  un refactor es una operación aparte y explícita.
- **El catálogo se justifica con datos**: el criterio de aceptación de M3 es un benchmark de
  tareas de comprensión resueltas con menos tokens que leyendo archivos. Si una herramienta
  no ayuda en ese benchmark, se saca.

### La cuarta superficie

El **formato en disco** ([ADR-0005](0005-formato-de-indice.md)) es consumible sin proceso
corriendo, documentado en `docs/index-format.md`.

## Consecuencias

**Bueno**
- Una sola implementación de cada consulta: no hay superficie de segunda.
- Escribir el núcleo JSON-RPC una vez sirve para MCP, LSP y RPC local — la mejor relación
  costo/beneficio de todo lo in-house de [ADR-0002](0002-java-lts-sin-frameworks.md).
- La UI queda automáticamente testeable de punta a punta por RPC, sin robot de UI.
- Un agente puede usar minide sin abrir la UI.

**Malo**
- El motor de consultas se vuelve un punto de acoplamiento: todo pasa por ahí, y un cambio
  de API impacta a cuatro consumidores.
- Diseñar buenas herramientas MCP es difícil y no se resuelve razonando: hay que medir.
- Exponer refactors a un agente es potente y riesgoso. Por eso `preview_refactor` está en el
  catálogo inicial y "aplicar" no.

## Alternativas consideradas

- **Solo MCP.** Es lo que Claude Code habla nativamente, pero deja afuera scripts y
  clientes propios.
- **Una biblioteca embebible.** Obliga a los consumidores a ser JVM y a compartir proceso.
- **REST.** Más familiar, pero significaría dos protocolos en el proyecto en vez de uno,
  cuando MCP y LSP ya nos imponen JSON-RPC.
