<!-- PGX-WIKI-ES/1 source=es/Development-Preview-and-Release-Model.md source-sha256=35ee814efdbfceb347a25adc8334c5b7198669e6629d6656bedb742290c9e0db body-sha256=9fca668a4688436610e9c100951d06a144403eaccf35f78b5d666ae7cccd33f4 -->
# Versión preliminar de desarrollo y modelo de versiones

[English](Development-Preview-and-Release-Model)

PGX se publica antes de `1.0` para que otros desarrolladores puedan inspeccionar
la arquitectura, probar los sistemas incluidos y aportar observaciones antes de
estabilizar las API.

- Las API y configuraciones pueden cambiar entre versiones `0.x`.
- Cada directorio `versions/pgx-vX.Y.Z/ue-<engine-version>/` define su propio límite de plugins y soporte.
- No se recomienda todavía el uso en producción.
- La única rama `release` conserva el catálogo acumulado de versiones.
- Las etiquetas y publicaciones de GitHub son límites inmutables.
- Las correcciones avanzan mediante una versión nueva.

Para instalar PGX, utiliza preferiblemente el artefacto específico adjunto a la
publicación. Los archivos automáticos de código fuente de GitHub contienen el
catálogo acumulado, no solo el directorio de una versión.

El camino hacia `1.0` incluye una matriz de compatibilidad mantenida, ampliar el
proyecto de ejemplo reproducible, cambios de API y deprecaciones documentados,
migraciones y procesos estables de publicación y contribución.
