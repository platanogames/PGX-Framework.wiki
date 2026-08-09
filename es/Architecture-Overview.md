# Arquitectura

PGX utiliza el modelo nativo de extensión de Unreal Engine: plugins, módulos,
subsistemas, Data Assets, configuración, interfaces, librerías Blueprint y
módulos de editor.

## Capas

1. **PGXCore** aporta contratos compartidos, configuración, registros de datos,
   mensajes, manejadores de eventos, registros de diagnóstico, trazas,
   observabilidad y validación.
2. **Sistemas de tiempo de ejecución** conservan sus tipos y subsistemas de
   dominio.
3. **Herramientas de editor** permiten autoría, inspección y diagnóstico sin ser
   la autoridad durante la ejecución.

Los sistemas de tiempo de ejecución dependen de PGXCore, no de otros sistemas
hermanos. La coordinación opcional utiliza mensajes tipados, Gameplay Tags,
interfaces y registros de PGXCore. PGXEditorTools solo reúne herramientas de
editor y no participa durante la ejecución.

La versión preliminar contiene 21 módulos `Runtime`, 24 `Editor`, 2
`UncookedOnly` y 1 `DeveloperTool`. El tipo de módulo forma parte de los límites
de cada objetivo de compilación.
