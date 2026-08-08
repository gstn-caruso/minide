# 0008 · Sin integración con git ni ningún VCS

- **Estado:** Aceptada
- **Fecha:** 2026-08-07

## Contexto

Todo IDE moderno trae integración con git: diffs, blame, historial, staging, resolución de
conflictos, branches. Es una expectativa tan fuerte que su ausencia se lee como una carencia.

También es una de las áreas más caras que existen. Hacerla bien significa un cliente git
correcto o el manejo del binario externo, una UI de diff, merge de tres vías, manejo de
repos grandes, submódulos, LFS, worktrees, y una superficie enorme de casos borde donde
equivocarse le cuesta trabajo perdido a alguien.

El usuario lo excluyó explícitamente del alcance.

## Decisión

**minide no integra git ni ningún sistema de control de versiones.** Sin diffs, sin blame,
sin historial, sin staging, sin branches, sin resolución de conflictos.

### Qué sí es válido, y no cuenta como integración

- **Leer `.gitignore`** para decidir qué no indexar. Es leer un archivo de configuración de
  exclusiones que ya existe en el proyecto; no requiere entender git ni tocar `.git/`. Lo
  mismo vale para otros archivos de ignore.
- **Ignorar el directorio `.git/`** al escanear.
- **Detectar que el árbol de trabajo cambió por fuera** (un `checkout`, un `pull`) mediante
  el file watcher y los hashes de contenido, y reindexar lo que corresponda. minide no sabe
  *por qué* cambió el archivo, y no necesita saberlo.

La frontera es simple: **minide lee el árbol de trabajo, nunca la base de datos del VCS.**

## Consecuencias

**Bueno**
- Se elimina la funcionalidad más cara del alcance, y con ella toda una clase de bugs
  destructivos: minide no puede perder trabajo de nadie porque no escribe en el VCS.
- El modelo de archivos se mantiene simple: hay un árbol de trabajo, y punto.
- Refuerza el posicionamiento. minide es para leer, navegar y anotar; el VCS lo maneja la
  herramienta que el usuario ya usa, que casi siempre es mejor que la de un IDE.

**Malo**
- Nadie va a usar minide como único entorno: convive con una terminal o un cliente git. Es
  una consecuencia aceptada, no un problema a resolver.
- **Las anotaciones pagan un precio real** ([ADR-0007](0007-anotaciones-locales.md)): sin
  historial de git no se pueden seguir renames y movimientos de código con certeza. El
  anclaje en cascada es la mitigación, y por eso su tasa de acierto se mide en vez de
  prometerse.
- No hay "solo indexar lo que cambió desde el último commit", que sería una optimización
  natural del indexado.

## Alternativas consideradas

- **Integración completa.** Descartada por alcance explícito del usuario y por costo.
- **Solo lectura (blame y diff, sin escritura).** Tentador, y bastante más barato que la
  integración completa. Descartado igual: es la puerta de entrada por la que se cuela el
  resto, y no es necesario para leer, navegar ni anotar. Si algún día se justifica, entra
  por un ADR que reemplace a este.
- **Vía plugin.** No hay sistema de plugins, y no lo va a haber antes de M7.
