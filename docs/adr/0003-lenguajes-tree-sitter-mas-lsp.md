# 0003 · Soporte de lenguajes: tree-sitter + LSP, con escalera de precisión

- **Estado:** Aceptada
- **Fecha:** 2026-08-07

## Contexto

El objetivo declarado es "cualquier lenguaje, tipo IntelliJ". Hay una tensión de fondo:

- IntelliJ logra su precisión con un **modelo semántico propio por lenguaje** (PSI +
  resolución de tipos). Es lo que hace posibles sus refactors. También es la razón por la
  que cada lenguaje nuevo cuesta años-persona.
- **LSP** da semántica precisa reutilizando servidores existentes, pero solo para los
  lenguajes que tienen servidor, con calidad despareja, arranque lento, y un protocolo
  pensado para editar un archivo — no para indexar un repo entero.
- **tree-sitter** da árboles sintácticos incrementales para cientos de lenguajes con un
  costo marginal casi nulo por lenguaje, pero no resuelve tipos, herencia ni dispatch
  dinámico.

Ninguna de las tres, sola, cumple el objetivo.

## Decisión

**Dos capas, con la sintáctica como piso universal y la semántica como mejora opcional.**

1. **Capa sintáctica (tree-sitter) — siempre presente.** Parseo incremental, resaltado,
   outline, plegado, y extracción de definiciones/referencias con queries `tags.scm` y
   scopes léxicos con `locals.scm`. Agregar un lenguaje es agregar su grammar y sus `.scm`:
   **cero código Java**.
2. **Capa semántica (LSP) — opcional, por lenguaje.** Cuando hay servidor disponible, sus
   respuestas *reemplazan* a las sintácticas. Cuando no lo hay, o se cae, o todavía está
   arrancando, minide sigue funcionando con la capa sintáctica.

### La escalera de precisión

Toda respuesta del motor de consultas viaja etiquetada con su origen:

| Nivel | Origen | Garantía |
|---|---|---|
| `exact` | Language server | Resolución semántica real. Confiable para refactorizar. |
| `syntactic` | tree-sitter + scopes léxicos | Correcta dentro del scope léxico. Puede confundir símbolos homónimos de scopes distintos. |
| `textual` | Búsqueda de texto | Solo coincidencia de nombre. Punto de partida, no respuesta. |

La etiqueta es parte del contrato público: la UI la muestra, la API la devuelve, el motor de
refactors la usa para decidir si un refactor es seguro
([ADR-0009](0009-motor-de-refactors.md)).

**El LSP nunca es un requisito.** Ningún camino crítico espera a un language server, y el
arranque de minide no depende de ninguno.

## Consecuencias

**Bueno**
- Un lenguaje nuevo cuesta horas, no meses. El objetivo "cualquier lenguaje" es real.
- Sin servidor, minide sigue siendo útil: es lo que M2 entrega antes de que exista el
  cliente LSP.
- La imprecisión queda declarada en vez de disfrazada. Para un agente esto es información
  accionable: `syntactic` significa "verificá antes de actuar".
- El índice completo del repo lo construimos nosotros, sin depender de que un servidor
  quiera indexar todo.

**Malo**
- Dos caminos de código para las mismas consultas, y hay que mantener ambos coherentes.
- La fusión de resultados (sintáctico + semántico) tiene casos borde: rangos que no
  coinciden, servidor que responde tarde, resultados contradictorios. Regla: gana el
  `exact`, y la discrepancia se registra en logs para diagnóstico.
- La precisión percibida varía mucho entre lenguajes. Es honesto, pero puede leerse como
  inconsistencia.

**Pendiente**
- Medir en M5 cuánto mejora realmente el LSP sobre la línea de base sintáctica, por
  lenguaje. Si la mejora es marginal en alguno, no vale la pena integrarlo.

## Alternativas consideradas

- **Modelo semántico propio (tipo PSI).** Es el techo de calidad, y el fin de "cualquier
  lenguaje". Descartado por alcance.
- **Solo LSP.** Rápido de arrancar, pero el índice queda limitado a lo que cada servidor
  quiera exponer, no hay soporte para lenguajes sin servidor, y la funcionalidad depende de
  procesos ajenos que se caen.
- **Solo tree-sitter.** Uniforme y sin dependencias externas, pero techo bajo: los refactors
  semánticos y la navegación precisa quedan fuera de alcance para siempre.
