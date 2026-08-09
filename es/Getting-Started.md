# Primeros pasos

La instantánea ampliada contiene 26 plugins, 48 módulos y 1.305 archivos de
plugin exportados. En Unreal Engine 5.6, con objetivos Windows Development,
superó las recompilaciones limpias de Editor y Game y las 344/344 pruebas de
Automation. Consulta [Compilación y validación](Build-and-Validation) para ver
los recuentos exactos y sus límites.

1. Descarga una versión `0.x` etiquetada.
2. Cierra Unreal Editor.
3. Copia los plugins necesarios sin renombrarlos.
4. Incluye PGXCore y todas las dependencias declaradas por los descriptores.
5. Regenera los archivos de proyecto y compila el objetivo previsto.
6. Ejecuta las pruebas correspondientes a la selección.
7. Configura un sistema cada vez.

No se considera validada ninguna combinación arbitraria de plugins. Al informar
de un problema, registra la revisión, la versión de Unreal, la plataforma, el
objetivo, los plugins habilitados y los pasos exactos.
