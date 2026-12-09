<!-- PGX-WIKI-ES/1 source=es/Getting-Started.md source-sha256=8a5e151ad277f999f28725c291306a7d1e9eb42838197f2bb262898da5a55f3a body-sha256=3498058ca8e69fa6819f9f5a25d52f5490849f048f1338ad3adc1c5acea69a52 -->
# Primeros pasos

[English](Getting-Started)

La instantánea `v0.1.1` contiene 26 plugins y 48 módulos. En Unreal Engine 5.7.4,
con objetivos Windows Development, superó 792/792 acciones de Editor, 414/414
acciones de Game, 242/242 pruebas de Automation de Editor, 115/115 pruebas de
Automation de Game y 3/3 pruebas `PGX.Demo`. Consulta
[Compilación y validación](ES-Build-and-Validation) para conocer los límites.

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

<!-- pgx-docs:demo-counter -->
## Demo: ¿cuándo cuenta una interacción?

La demo elige el próximo número; GameFlow valida el estado y Save persiste los datos. Solo se confirma el contador si guardar devuelve éxito. Ante un error se restaura el valor previo y, cuando procede, se solicita volver al estado anterior.

```mermaid
flowchart TD
  accTitle: Demo: ¿cuándo cuenta una interacción?
  accDescr: La demo elige el próximo número; GameFlow valida el estado y Save persiste los datos. Solo se confirma el contador si guardar devuelve éxito. Ante un error se restaura el valor previo y, cuando procede, se solicita volver al estado anterior.
  A["La demo recibe la interacción"] --> B["Calcula el próximo contador"]
  B --> C{"¿GameFlow acepta el cambio de estado?"}
  C -->|No| F["Termina sin escribir el nuevo valor"]
  C -->|Sí| D["Escribe el valor provisional en el dominio"]
  D --> E{"¿SaveContext devuelve éxito?"}
  E -->|Sí| G["Confirma el nuevo contador"]
  E -->|No| H["Restaura el valor anterior en memoria"]
  H --> I["Si procede, solicita volver al estado anterior"]
```

[Abrir SVG](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/demo-contador.svg) · [Fuente Mermaid](https://raw.githubusercontent.com/wiki/platanogames/PGX-Framework/diagrams/es/demo-contador.mmd).
<!-- /pgx-docs:demo-counter -->
