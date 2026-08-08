# Wiki de PGX Framework

> **Versión preliminar de desarrollo (`0.x`):** PGX se publica para evaluar su arquitectura
> y sus API mientras continúa el desarrollo. Puede haber cambios incompatibles y
> todavía no se recomienda para producción.

PGX es un conjunto de plugins en C++ para Unreal Engine 5. Extiende los modelos
nativos de plugins, módulos, subsistemas, Data Assets, Gameplay Tags, Blueprint
y herramientas de editor.

[English](../Home) · [Repositorio](https://github.com/platanogames/PGX-Framework)
· [Primeros pasos](Getting-Started) · [Matriz de plugins](Public-Plugin-Matrix)

## Límite público actual

El candidato contiene **12 plugins y 23 módulos**:

- **Fundación:** PGXCore.
- **Tiempo de ejecución:** Audio, Game Flow, Loading, observación de memoria/GC,
  PSO y Save.
- **Editor:** inspectores integrados, documentación, creación de estructuras
  base, tutoriales y flujos de control de versiones.

Los componentes que no aparecen en el repositorio público quedan fuera de la API
y del límite de soporte de esta versión preliminar.

El candidato se ha compilado desde un árbol exportado limpio con Unreal Engine
5.6 para un target de editor en Windows. No implica todavía compatibilidad con
compilaciones empaquetadas, otras plataformas o todas las versiones del motor.

## Ruta recomendada

1. [Versión preliminar y modelo de versiones](Development-Preview-and-Release-Model)
2. [Primeros pasos](Getting-Started)
3. [Matriz pública de plugins](Public-Plugin-Matrix)
4. [Arquitectura](Architecture-Overview)
5. [Compilación y validación](Build-and-Validation)
