# 0007 · Anotaciones locales con anclaje en cascada

- **Estado:** Aceptada
- **Fecha:** 2026-08-07

## Contexto

Anotar código mientras se lo lee es una de las tres apuestas del producto. La pregunta
difícil no es dónde guardar la nota: es **cómo hacer que siga apuntando a lo correcto
cuando el código cambia**. Un archivo se reformatea, una función se mueve doscientas líneas
más abajo, se renombra un símbolo, alguien inserta imports arriba — y una nota anclada a
"archivo X, línea 42" pasa a señalar algo que no tiene nada que ver.

Anclar mal es peor que no anclar: una nota que apunta al lugar equivocado desinforma con
apariencia de autoridad. Y como las anotaciones también las va a leer un agente
([ADR-0006](0006-superficie-para-agentes.md)), el daño se multiplica.

Restricción adicional del proyecto: **sin integración con VCS**
([ADR-0008](0008-sin-integracion-vcs.md)), así que no podemos apoyarnos en el historial de
git para seguir el código.

## Decisión

**Las anotaciones viven fuera del código fuente, y se re-anclan por cascada al cargarlas.**

### Almacenamiento

- En `.minide/annotations/`, en formato de texto legible y diffeable, **separado del índice**
  (el índice es caché descartable; las anotaciones son datos del usuario y no se pueden
  perder nunca).
- Se pueden exportar e importar como texto. Que el usuario decida si las versiona o no.
- Nunca se tocan los archivos fuente: minide no inserta comentarios en el código.

### Modelo

Tres alcances: **rango** (unas líneas), **símbolo** (una función, una clase) y **archivo**.
Cada anotación tiene texto libre, tags y fechas.

Cada anotación guarda **cuatro anclas redundantes**, no una:

1. el rango exacto (archivo, línea, columna) más el hash del contenido del archivo,
2. el **path del símbolo** contenedor según el índice (`paquete/Clase/metodo`),
3. un **fingerprint del texto anclado** y de unas líneas de contexto,
4. el texto anclado, literal.

### Re-anclaje en cascada

Al abrir un archivo cuyo hash cambió, se intenta en orden:

1. **Rango exacto** — si el hash del archivo coincide, listo.
2. **Path de símbolo** — si el símbolo sigue existiendo (aunque se haya movido), la nota lo
   sigue. Cubre el caso más común: código que se mueve.
3. **Fingerprint del texto** — se busca el fragmento anclado en el archivo, tolerando
   cambios de espaciado. Cubre reformateos.
4. **Huérfana** — no se pudo re-anclar. La nota **no se borra**: pasa a un estado visible en
   el que la persona la re-ancla a mano o la descarta.

**Regla que no se negocia:** una anotación nunca se pierde ni se re-ancla en silencio. Cada
anotación re-anclada por los pasos 2 o 3 queda marcada con el método que la resolvió, y la
UI lo muestra.

### Medición

El criterio de aceptación de M4 es un corpus de anotaciones sometido a transformaciones
conocidas (reformateo, mover función, renombrar símbolo, insertar arriba, borrar el código
anclado) con la **tasa de re-anclaje correcto medida y publicada**. Es un problema sin
solución perfecta: lo tratamos como un problema de calidad medible, no como una promesa.

## Consecuencias

**Bueno**
- Anotar no ensucia el código ni obliga a commitear nada.
- El caso frecuente (código que se mueve dentro del archivo) lo resuelve el paso 2 usando el
  índice que ya tenemos: la inversión de M2 se paga de nuevo acá.
- "Huérfana" como estado de primera clase convierte el fracaso en información en vez de en
  pérdida de datos.
- Las anotaciones enriquecen el contexto del agente: notas que una persona escribió sobre
  código que el agente está por tocar.

**Malo**
- Cuatro anclas por anotación es más almacenamiento y más código de mantenimiento.
- El paso 3 puede producir falsos positivos en código repetitivo (boilerplate, tests muy
  parecidos). Mitigación: exigir un umbral de similitud alto y marcar el resultado como
  re-anclado por fingerprint, nunca como exacto.
- Sin VCS no podemos seguir renames de archivo con certeza: mover un archivo puede
  huerfanar sus notas. Se mitiga con el file watcher (detección de rename por hash de
  contenido), pero no se resuelve del todo.

## Alternativas consideradas

- **Comentarios en el código fuente.** Se mueven solos con el código, gratis. Pero modifican
  archivos del usuario, contaminan los diffs y no sirven para anotar código ajeno o de solo
  lectura — que es justo el caso de uso central de minide.
- **Solo línea y archivo (tipo bookmark).** Trivial de implementar, se rompe con la primera
  edición.
- **Anclaje basado en el historial de git.** Es lo que hace el estado del arte, y está
  vedado por [ADR-0008](0008-sin-integracion-vcs.md).
- **Base de datos externa / servicio.** Contradice "local" y suma infraestructura.
