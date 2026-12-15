# Instrucciones para trabajar en Sumas

## SDD y fuentes de contexto

- Consulta [SDD](docs/sdd.md) al iniciar, reanudar o cerrar una especificación. Para funcionalidades significativas, exige especificación y plan aprobados antes de implementar.
- Consulta Notion al definir una especificación nueva, aclarar requisitos de negocio o resolver dudas sobre decisiones generales. Revisa el roadmap y los hitos al iniciar una especificación.
- Usa el repositorio como fuente de verdad técnica y de seguimiento de la implementación. Ejecuta los planes aprobados prioritariamente con su código y documentación. Mantén el seguimiento de las tareas técnicas únicamente en el repositorio.
- Al reanudar, identifica la especificación activa, lee sus documentos SDD, revisa `git status` y continúa desde la tarea pendiente documentada. Conserva el trabajo existente y consulta también el `AGENTS.md` de cada aplicación afectada.
- Avanza de forma autónoma dentro del plan. Mantén los documentos SDD y los ADR al día. Eleva al usuario los bloqueos, cambios de alcance o arquitectura y dependencias no autorizadas.
- Registra commits locales incrementales por unidades cohesionadas, completadas y verificadas dentro del plan autorizado. Usa Conventional Commits e incluye sus cambios documentales. Solicita autorización antes de hacer push, merge, publicar, conectar servicios operativos o ejecutar operaciones destructivas.
- Obtén la aprobación explícita del usuario para cerrar una especificación y registra el cierre en su documentación SDD. Obtén autorización antes de avanzar a otra especificación.

## Ingeniería

- Aplica la [arquitectura](docs/architecture.md), las [convenciones](docs/conventions.md) y las reglas de [seguridad](docs/security.md). Justifica nuevas dependencias y conserva el lockfile cuando corresponda.
- Ejecuta las [verificaciones](docs/testing.md) aplicables, revisa el diff y registra resultados y pendientes.
- Usa [Archify](docs/sdd.md#archify) como apoyo para diagramas y revisión. Mantén el cumplimiento arquitectónico en el código y sus verificaciones.
