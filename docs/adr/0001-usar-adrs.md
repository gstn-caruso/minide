# 0001 · Registrar decisiones de arquitectura como ADRs

- **Estado:** Aceptada
- **Fecha:** 2026-08-07

## Contexto

minide arranca de cero y con un alcance grande: cualquier lenguaje, índice para agentes,
motor de refactors. Las decisiones que se toman ahora (stack, formato de índice, cómo se
soportan los lenguajes) van a condicionar todo lo que venga después, y el motivo detrás de
cada una se evapora en semanas.

Sin registro, pasan dos cosas conocidas: la misma discusión se repite cada tres meses, y
alguien —incluido el autor original, o un agente trabajando sobre el repo— revierte una
decisión sin enterarse de qué la sostenía.

## Decisión

Registramos toda decisión de arquitectura como un ADR en `docs/adr/`, numerado
secuencialmente, con el formato descrito en el [README](README.md).

Es un ADR si se cumple alguna de estas condiciones:

- afecta a más de un módulo,
- es cara de revertir,
- se discutió más de una vez,
- o alguien va a preguntar "¿por qué está hecho así?".

No es un ADR una elección de nombres, un detalle de implementación local, ni algo que se
cambia con un commit.

## Consecuencias

**Bueno**
- El "por qué" queda al lado del código, versionado con él.
- Un agente que trabaja sobre el repo puede leer las restricciones en vez de inferirlas.
- Cambiar de idea es barato y explícito: se escribe un ADR que reemplaza al anterior.

**Malo**
- Fricción por decisión: hay que escribir.
- Riesgo de ADRs que envejecen sin marcarse como reemplazados. Mitigación: revisar el
  índice al cerrar cada hito del roadmap.

## Alternativas consideradas

- **Documentar en el README**: se vuelve ilegible y pierde el rastro de la evolución.
- **No documentar**: es el estado por defecto, y es el problema que esto resuelve.
- **Wiki o issues**: se desincroniza del código y no viaja con el clone.
