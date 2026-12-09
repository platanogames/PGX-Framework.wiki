<!-- PGX-WIKI-ES/1 source=es/Cross-Plugin-Communication.md source-sha256=de8cd1715a77245bc5eb93d34e667e0a28fc1976dda62344124cc37f5220ac40 body-sha256=e84613ed87a1d6c2395ef1e0a92ce32e1e4c11547e24d7b8f7ec8fbb647397d5 -->
# Comunicación entre plugins

[English](Cross-Plugin-Communication)

PGX separa las dependencias de compilación de la coordinación durante la
ejecución.

- **Mensajes tipados:** datos publicados en canales identificados por
  Gameplay Tags.
- **Gestores de eventos:** un Gameplay Tag selecciona una clase de comportamiento
  con ciclo de vida efímero, en caché o `singleton`.
- **Interfaces:** expresan capacidades compartidas sobre objetos concretos.
- **Registros:** descubren recursos o extensiones etiquetadas.
- **Delegados:** notifican cambios dentro de una dependencia ya existente
  mediante los delegados de Unreal Engine.

GameFlow, PSO y Loading intercambian estado y progreso mediante mensajes de
PGXCore, sin dependencias directas entre sus módulos de tiempo de ejecución.
