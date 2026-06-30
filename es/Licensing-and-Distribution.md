# Licencia y Distribución

PGX Framework es **open source**, bajo la **Apache License 2.0**. El código fuente completo es público: puedes leerlo, clonarlo, compilarlo, modificarlo y distribuirlo — incluso en productos comerciales — bajo los términos de Apache-2.0. No hay invitación, ni tier, ni umbral de ingresos.

> **Estado: Desarrollo Temprano (0.x).** PGX es funcional y se usa activamente, pero las APIs pueden cambiar entre versiones hasta la primera versión estable (1.0).

---

## Modelo de Licencia

PGX está bajo la **Apache License 2.0** ([texto completo](https://www.apache.org/licenses/LICENSE-2.0)). En resumen:

- **Gratis para cualquier uso**, incluidos productos comerciales, sin regalías ni reparto de ingresos.
- **Una concesión de patentes** perpetua, mundial y libre de regalías por parte de los contribuidores, además de la licencia de copyright.
- **Modifica y redistribuye libremente**, siempre que conserves los avisos de copyright, patentes, marcas y atribución existentes e indiques los cambios que hayas hecho.

El copyright lo conserva **Platano Games**; Apache-2.0 te concede los derechos anteriores sin transferir la propiedad.

---

## Lo que puedes hacer

- **Usar PGX en cualquier proyecto** — comercial o no, en solitario o en estudio, en cualquier número de productos.
- **Modificar libremente** — añade sistemas, quita sistemas, sobrescribe valores por defecto, extiende clases base. El Class Override Pattern existe precisamente para que esto sea sencillo.
- **Redistribuir** — comparte PGX o tus modificaciones bajo Apache-2.0.
- **Construir y vender extensiones verticales** (p. ej. un "FPS Kit" o "RPG Kit" sobre PGX) — tu extensión es tuya; PGX por debajo sigue siendo Apache-2.0.

## Requisitos de Atribución (Apache-2.0)

- Conserva los archivos `LICENSE` y `NOTICE` al redistribuir PGX o un derivado.
- Mantén las cabeceras de copyright/SPDX por archivo (`SPDX-License-Identifier: Apache-2.0` + `Copyright 2024-2026 Platano Games`).
- Si modificas un archivo, indica que lo cambiaste.

## Terceros / Unreal Engine

PGX está construido para Unreal Engine. Los archivos derivados de contenido o plantillas de muestra de Unreal Engine (incluido Lyra) llevan la cabecera `Copyright Epic Games, Inc. All Rights Reserved.`. Esas porciones siguen regidas por la **EULA de Unreal Engine** ([unrealengine.com/eula](https://www.unrealengine.com/eula)) y **no** están bajo Apache-2.0. Usar PGX implica cumplir tanto la licencia Apache-2.0 como la EULA de UE.

---

## Distribución

PGX vive en un repositorio público de GitHub. Clónalo, suelta los plugins en la carpeta `Plugins/` de tu proyecto (o en `Plugins/` del motor), genera los archivos de proyecto y compila.

- **Repositorio público** — código fuente completo de los plugins listos para producción, documentación y ejemplos.
- **Issues y Discussions** — reporta bugs y haz preguntas mediante las plantillas de issues y las Discussions del repositorio.
- **Releases** — versiones etiquetadas; la línea `0.x` precede a la primera estable `1.0`.

El repositorio incluye los **13 plugins listos para producción**. Los **19 plugins en fase temprana** (v0.0.1) están en desarrollo activo y pueden añadirse a la superficie pública según maduren.

---

## Servicios Profesionales Opcionales

El framework es gratis. Más allá de él, **Platano Games** ofrece servicios de pago opcionales para equipos que quieran ayuda directa. Estos financian el desarrollo continuo; ninguno restringe el acceso a PGX.

### Consultoría de Integración
Revisión arquitectónica de tu proyecto para determinar la estrategia óptima de integración de PGX — qué sistemas adoptar, cuáles personalizar, cómo estructurar tu capa específica de juego.

### Desarrollo de Sistemas a Medida
Desarrollo por encargo de nuevos sistemas PGX o modificaciones a los existentes, entregados como código fuente siguiendo las convenciones de PGX.

### Formación de Equipos
Programas estructurados sobre arquitectura de PGX, patrones de extensión, herramientas de editor y buenas prácticas — remoto o presencial, adaptado al nivel de tu equipo.

### Revisión de Código
Revisión de tu código basado en PGX en cuanto a cumplimiento arquitectónico, rendimiento y buenas prácticas — valiosa durante la preproducción para establecer patrones que escalen.

### Platano Games Academy
Educación construida en torno a PGX: arquitectura profesional de juegos en C++ enseñada a través de un framework real, con calidad de producto.

---

## ¿Por qué open source?

### Adopción
Un framework se gana la confianza cuando los desarrolladores pueden clonarlo, leer cada línea, compilarlo y probarlo. El open source elimina la caja negra y deja que los estudios evalúen PGX por sus méritos.

### Sostenibilidad
El desarrollo se financia con los servicios opcionales alrededor del framework (consultoría, formación, trabajo a medida, educación) — no cobrando por el núcleo. El núcleo crece porque más usuarios significan más colaboraciones.

### Developer-First
Los desarrolladores merecen entender, depurar y modificar sus herramientas. Apache-2.0 da código fuente completo más una concesión de patentes, así que adoptar PGX no conlleva riesgo legal oculto.

---

## Visión a Largo Plazo

PGX está diseñado como una inversión para toda una carrera que crece con el ecosistema de Unreal Engine:

- **Nuevos sistemas** — los plugins L2 en fase temprana (Input, Camera, UI, Ability, Inventory y otros) se están desarrollando activamente hacia la madurez de producción.
- **Actualizaciones del motor** — cada nueva versión de UE recibe una rama dedicada de PGX.
- **Mejoras de calidad** — análisis estático, auditorías de paneles y pasadas de calidad de código son continuos.
- **Evolución de las herramientas** — paneles de editor, integración con el Content Browser y flujos de desarrollo se refinan continuamente.

La arquitectura (topología estrella, configuración data-driven, comunicación por mensajes) está diseñada para acomodar el crecimiento sin cambios disruptivos una vez llegue `1.0`.

---

## Preguntas Frecuentes (Licencia)

**P: ¿PGX es realmente gratis para uso comercial?**
Sí. Apache-2.0 permite el uso comercial sin cuota, sin regalías y sin reparto de ingresos.

**P: ¿Tengo que liberar mi juego como open source si uso PGX?**
No. Apache-2.0 es permisiva — no te obliga a publicar tu propio código. Solo conservas los avisos de atribución de PGX.

**P: ¿Puedo vender un kit construido sobre PGX?**
Sí. Tu extensión es tu propio producto. PGX por debajo sigue siendo Apache-2.0; conserva sus avisos.

**P: ¿Cómo consigo PGX?**
Clona el repositorio público de GitHub. No hace falta invitación ni solicitud de licencia.

**P: ¿Y el código de Unreal Engine que hay en el repo?**
Los archivos marcados `Copyright Epic Games, Inc.` se rigen por la EULA de UE, no por Apache-2.0. Cumple ambas.

---

## Contacto

Para servicios profesionales, programas educativos o consultas de colaboración:

**Web:** [www.platanogames.es](https://www.platanogames.es)

**Platano Games** — Herramientas de desarrollo de videojuegos profesionales y educación.
