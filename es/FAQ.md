# Preguntas frecuentes

## ¿Está PGX listo para producción?

No. Es una versión preliminar de desarrollo para evaluación técnica.

## ¿Qué incluye ahora?

12 plugins y 23 módulos. La etiqueta de Git del repositorio define el límite
exacto.

## ¿Qué versión de Unreal está validada?

El candidato actual tiene una compilación limpia de editor UE 5.6 en Windows.
Todavía no hay una matriz amplia de versiones, plataformas y objetivos de
compilación.

## ¿Puedo habilitar cualquier plugin de forma aislada?

No debe asumirse. Sigue los descriptores y reglas de módulo. La constelación
completa es el límite verificado actual.

## ¿Cómo se comunican los sistemas?

Mediante mensajes tipados, Gameplay Tags, interfaces, registros y `delegates` de
PGXCore, sin dependencias directas entre sistemas hermanos durante la ejecución.

## ¿Hay un proyecto de ejemplo?

El proyecto de ejemplo público mantenido sigue en preparación.
