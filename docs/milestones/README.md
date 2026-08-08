# Detalle ejecutable de los experimentos

El [ROADMAP](../../ROADMAP.md) dice **qué** probamos y **por qué**. Estos documentos dicen
**cómo**: módulos, responsabilidades, tareas y los primeros tests que fallan.

Solo se detallan los experimentos que están por empezar. Detallar E5 hoy sería inventar:
lo que aprendamos en E2 y E3 va a cambiarlo.

| Experimento | Estado | Detalle |
|---|---|---|
| E0 · Esqueleto que camina | listo para empezar | [e0-esqueleto.md](e0-esqueleto.md) |
| E1 · Sintaxis universal | detallado | [e1-sintaxis.md](e1-sintaxis.md) |
| E2 · Índice y navegación | detallado | [e2-indice.md](e2-indice.md) |
| E3 · Comprensión | solo roadmap | — |
| E4 · Superficie para agentes | solo roadmap | — |
| E5 · Anotaciones y recorridos | solo roadmap | — |
| E6 · Semántica (LSP) | solo roadmap | — |
| E7 · Refactors | solo roadmap | — |
| E8 · Editor serio | solo roadmap | — |

## Cómo se relacionan con las issues

Cada tarea de estos documentos es **una issue de GitHub**, etiquetada con su experimento.
La issue es la unidad de trabajo; el documento es el contexto que la explica.

Si una tarea no entra en un PR chico, está mal cortada: partirla.

## Convenciones de trabajo

- **TDD.** Cada tarea arranca por el test que falla. Los documentos incluyen el primero de
  cada tanda para que no haya que inventarlo.
- **Tidy First.** Si antes de una tarea hace falta limpieza, va en un commit —y una issue—
  aparte.
- **Un módulo Maven nuevo aparece cuando hace falta**, no antes. E0 crea tres; el resto
  llegan con el experimento que los necesita.
