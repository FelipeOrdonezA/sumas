# Sumas

Sumas es un proyecto para automatizar el registro de sumas. El Hito 0.1 establece los fundamentos de ingeniería para su desarrollo.

El repositorio contiene la documentación de ingeniería y las instrucciones de cada aplicación. El arranque de React/Vite, Fastify, pnpm Workspaces, Docker Compose, la persistencia de prueba y CI corresponde al siguiente tramo del Hito 0.

## Trabajar en el repositorio

1. Revisa `git status` y lee las [instrucciones de trabajo](AGENTS.md).
2. Consulta la [especificación de inicialización](specs/001-initialization/spec.md) o la especificación de la tarea vigente.
3. Sigue la [metodología SDD](docs/sdd.md) y registra la evidencia en la revisión de esa especificación.

## Documentación

| Guía | Contenido |
| --- | --- |
| [Arquitectura](docs/architecture.md) | Monorepo, aplicaciones, módulos y límites de dependencias. |
| [Convenciones](docs/conventions.md) | Nombres, tipos, contratos, fechas, logs y cambios. |
| [Seguridad](docs/security.md) | Configuración, credenciales, datos y entornos. |
| [Pruebas y controles](docs/testing.md) | Verificaciones previstas y condiciones de fallo. |
| [Sistema de diseño](docs/design-system.md) | Lineamientos de interfaz y decisiones pendientes. |
| [ADR](docs/adr/README.md) | Registro de decisiones arquitectónicas. |
| [Plantilla SDD](specs/000-template/spec.md) | Punto de partida para una especificación significativa. |

El [espacio Sumas en Notion](https://app.notion.com/p/Sumas-4362a49f6c6180cc9011d60ab28e4c5a) contiene el contexto general y la planeación. Los requisitos técnicos, tareas y evidencias se mantienen en Git.
