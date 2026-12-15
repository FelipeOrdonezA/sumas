# Instrucciones para trabajar en Sumas

- Antes de editar, ejecuta `git status`, lee la especificación vigente y conserva el trabajo existente. Para cambios en API o web, consulta también el `AGENTS.md` de cada aplicación afectada.
- Sigue [SDD](docs/sdd.md). Implementa únicamente el alcance aprobado. Si encuentras una contradicción o necesitas cambiar un requisito, una decisión arquitectónica o el stack, regístralo y pide aprobación antes de aplicar el cambio.
- Respeta los límites de [arquitectura](docs/architecture.md) y las [convenciones](docs/conventions.md). Usa TypeScript estricto y valida datos externos en los límites. Justifica nuevas dependencias y conserva el lockfile en los cambios que lo afecten.
- Sigue las reglas de [seguridad](docs/security.md). Usa datos sintéticos. Mantén credenciales fuera de Git, del frontend y de los logs. Solicita autorización para operaciones destructivas, conexiones a servicios operativos, commits y publicaciones.
- Ejecuta las [verificaciones](docs/testing.md) aplicables. Revisa el diff y deja evidencia de lo ejecutado, lo pendiente y los bloqueos. Mantén la aprobación humana visible antes de cerrar un hito.
- Usa [Archify](docs/sdd.md#archify) cuando el trabajo requiera un diagrama. Trata sus artefactos como apoyo para la revisión y mantén las reglas de arquitectura en el código y las verificaciones automatizadas.
