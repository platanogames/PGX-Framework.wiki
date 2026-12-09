<!-- PGX-WIKI-ES/1 source=es/Architecture-Overview.md source-sha256=a20db0944e2cc30141be3e218102b3fbb88d718b6cf00c7c1666ff8727284c87 body-sha256=9e0773fe7b9e6cad4cd093a7db9201cd2e597b4ac08daaf67d5a60ddecc447c1 -->
# Arquitectura

[English](Architecture-Overview)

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
