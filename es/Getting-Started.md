# Primeros pasos

## Límite validado

El candidato actual dispone de una compilación limpia de Unreal Engine 5.6 para
editor en Windows. Otras versiones, plataformas y objetivos empaquetados todavía
no forman parte de la compatibilidad publicada.

## Instalación para evaluación

1. Descarga o clona una etiqueta de Git de una versión preliminar de desarrollo.
2. Cierra el editor.
3. Copia los plugins seleccionados a `Plugins/` sin renombrarlos.
4. Incluye PGXCore y todas las dependencias declaradas en los descriptores. La
   constelación completa de 12 plugins es el límite verificado actual.
5. Regenera los archivos de proyecto y compila el objetivo de editor.
6. Configura y evalúa un sistema cada vez.

No ignores un aviso de dependencia ausente: añade la dependencia declarada o
deshabilita el plugin que la necesita.
