<!-- PGX-WIKI-ES/1 source=es/Editor-Integration.md source-sha256=1f3485735d9ad986a35e8dcc3ed5dc042551078fa1264eb336eef38d09fb170b body-sha256=8692f9dd3334eb819f7d9ff49d341b2011fa0ccb979a1de8fc29e85849cbbe30 -->
# Integración con el editor

[English](Editor-Integration)

- Los módulos de editor de cada sistema ofrecen herramientas de dominio.
- PGXEditorTools reúne los inspectores `Core`, `Registry`, `VersionControl` y los
  de los seis sistemas de tiempo de ejecución.
- PGXDocs gestiona navegación y validación documental.
- PGXScaffold prepara y ejecuta planes revisables para crear estructuras base.
- PGXTutorials ofrece tutoriales guiados.
- PGXVersionControl se apoya en el proveedor de control de versiones de Unreal.

Las herramientas pueden observar y validar la configuración y el estado. No
sustituyen la configuración guardada en los recursos ni forman parte de un
paquete de ejecución por el mero hecho de estar presentes en el código fuente.
