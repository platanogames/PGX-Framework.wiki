# Comunicación entre plugins

PGX separa las dependencias de compilación de la coordinación durante la
ejecución.

- **Mensajes tipados:** datos publicados en canales identificados por
  Gameplay Tags.
- **Gestores de eventos:** un Gameplay Tag selecciona una clase de comportamiento
  con ciclo de vida efímero, en caché o `singleton`.
- **Interfaces:** expresan capacidades compartidas sobre objetos concretos.
- **Registros:** descubren `assets` o extensiones etiquetadas.
- **Delegados:** notifican cambios dentro de una dependencia ya existente
  mediante los `delegates` de Unreal Engine.

GameFlow, PSO y Loading intercambian estado y progreso mediante mensajes de
PGXCore, sin dependencias directas entre sus módulos de tiempo de ejecución.
