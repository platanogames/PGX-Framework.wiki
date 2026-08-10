# Primeros pasos

La instantánea `v0.1.1` contiene 26 plugins y 48 módulos. En Unreal Engine 5.7.4,
con objetivos Windows Development, superó 792/792 acciones de Editor, 414/414
acciones de Game, 242/242 pruebas de Automation de Editor, 115/115 pruebas de
Automation de Game y 3/3 pruebas `PGX.Demo`. Consulta
[Compilación y validación](Build-and-Validation) para conocer los límites.

1. Descarga preferiblemente el artefacto específico adjunto a la publicación
   `v0.1.1` de GitHub. Los archivos automáticos contienen el catálogo acumulado.
2. Cierra Unreal Editor.
3. Copia los plugins necesarios desde `versions/pgx-v0.1.1/ue-5.7.4/Plugins/` sin
   renombrarlos.
4. Incluye PGXCore y todas las dependencias declaradas por los descriptores.
5. Regenera los archivos de proyecto y compila el objetivo previsto.
6. Ejecuta las pruebas correspondientes a la selección.
7. Configura un sistema cada vez.

No se considera validada ninguna combinación arbitraria de plugins. Al informar
de un problema, registra la revisión, la versión de Unreal, la plataforma, el
objetivo, los plugins habilitados y los pasos exactos.

Para inspeccionar una integración configurada, abre
`versions/pgx-v0.1.1/ue-5.7.4/Samples/PGXDemo/PGXDemo.uproject`. El ejemplo demuestra Message,
GameFlow, Save e InputBuffer. Los otros 22 plugins sirven para comprobar
dependencias, carga y enlazado, no como demostraciones durante la ejecución.
