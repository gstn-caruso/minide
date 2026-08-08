# 0010 · UI en Swing, con el núcleo headless-first

- **Estado:** Aceptada
- **Fecha:** 2026-08-07

## Contexto

minide necesita una UI de escritorio, y ya está decidido el stack: Java LTS sin
dependencias de runtime ([ADR-0002](0002-java-lts-sin-frameworks.md)). Eso deja pocas
opciones reales.

- **Swing** viene dentro del JDK. Cero dependencias, empaqueta con `jlink`, arranca rápido.
  Se ve anticuado por defecto y su componente de texto (`JTextComponent`) está pensado para
  documentos, no para editores de código con resaltado y millones de líneas.
- **JavaFX** salió del JDK en la versión 11: es una dependencia externa grande, con
  bibliotecas nativas propias por plataforma.
- **Compose Desktop** arrastra Kotlin y Skia.

Hay una consideración que pesa más que la elección misma: minide se consume tanto por UI
como por MCP, RPC y CLI ([ADR-0006](0006-superficie-para-agentes.md)). Si el núcleo depende
de la UI, tres de esas cuatro superficies quedan lisiadas.

## Decisión

**El núcleo es headless. La UI es Swing, y es un consumidor más.**

1. **Headless-first, y es lo que importa.** Los módulos `core`, `lang`, `index`, `rpc` y
   `cli` no tienen ninguna dependencia sobre la UI y se testean sin display. La UI se puede
   arrancar, reescribir o reemplazar sin tocarlos.
2. **Swing para el frontend**, por ser lo único que cumple "cero dependencias".
3. **El componente de edición se escribe en casa**, no se usa `JTextArea`: renderizado por
   viewport (solo lo visible), modelo de documento propio alimentado por el parseo
   incremental de [ADR-0004](0004-tree-sitter-via-ffm.md), margen para anotaciones
   ([ADR-0007](0007-anotaciones-locales.md)). Es la pieza de UI más cara y es inevitable en
   cualquiera de las opciones.
4. **La UI no tiene lógica propia.** Ninguna consulta ni refactor se implementa en la UI:
   todo pasa por el motor de consultas. Un test verifica que todo lo que hace la UI se puede
   pedir por RPC.

## Consecuencias

**Bueno**
- Cero dependencias y empaquetado simple con `jlink`/`jpackage`: un binario por plataforma
  sin JDK preinstalado.
- Arranque rápido y footprint chico, que es lo que permite el presupuesto de "< 2 s hasta
  árbol de archivos usable".
- La UI es reemplazable. Si Swing resulta insuficiente, se cambia el frontend sin tocar el
  núcleo — y eso es una decisión de M7, no de hoy.
- El núcleo headless se testea de punta a punta sin robot de UI ni display virtual.

**Malo**
- Swing se ve viejo si no se trabaja. Requiere esfuerzo deliberado en tema, tipografía,
  espaciado y HiDPI para no parecer una app de 2005.
- Escribir el componente de editor es trabajo serio: renderizado, selección, undo, cursores,
  scroll, accesibilidad.
- El modelo de un solo hilo de Swing (EDT) exige disciplina: **toda** consulta al índice o al
  LSP es asíncrona, o la UI se congela.

**Pendiente**
- Definir el sistema visual (tema claro/oscuro, tipografía monoespaciada, escala) en M0, no
  después: retrofitear consistencia visual es mucho más caro que empezar con ella.

## Alternativas consideradas

- **JavaFX.** Mejor toolkit para esto, con mejor renderizado de texto y CSS. Descartado por
  ser una dependencia externa grande con nativas propias: contradice
  [ADR-0002](0002-java-lts-sin-frameworks.md). Es la alternativa a reconsiderar si Swing
  resulta insuficiente.
- **Compose Desktop.** UI declarativa y moderna; arrastra Kotlin y Skia.
- **UI web (servidor local + browser).** Reusa el ecosistema web y el RPC local que ya
  existe, pero suma un stack entero de frontend y pierde la integración de escritorio.
- **Solo TUI.** Barata y coherente con "aburrido", pero el usuario pidió un IDE tipo
  IntelliJ, no un navegador de código en la terminal.
