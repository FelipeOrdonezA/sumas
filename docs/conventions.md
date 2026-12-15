# Convenciones de ingeniería

| Elemento | Convención |
| --- | --- |
| Identificadores técnicos | Inglés, con nombres descriptivos. |
| Interfaz y documentación funcional | Español. |
| Variables y funciones | `camelCase`. |
| Tipos, interfaces y componentes | `PascalCase`. |
| Archivos y directorios propios | `kebab-case`, con los nombres exigidos por herramientas y convenciones del repositorio, como `README.md` y `AGENTS.md`. |
| Constantes de configuración y variables de entorno | `UPPER_SNAKE_CASE`. |

- Usa TypeScript en modo estricto. Evita `any` explícito. Trata los datos sin comprobar como `unknown` y valídalos en runtime con Zod en el límite correspondiente.
- Define el contrato HTTP mediante OpenAPI y versiona la API bajo `/api/v1`. Modela los errores HTTP de forma coherente y conserva la causa en el servidor cuando sea útil y seguro.
- Usa Pino para logs estructurados. Aplica la [política de redacción](security.md#credenciales-y-logs).
- Persiste instantes en UTC y muestra fechas en `America/Bogota`. Para fechas de calendario, documenta el significado en el contrato y evita convertirlas implícitamente en instantes.
- Versiona las migraciones y revisa su efecto sobre integridad, permisos y datos existentes. Los cambios destructivos requieren autorización expresa.
- Escribe comentarios que expliquen un motivo, una restricción o una decisión relevante.
- Usa ESLint para análisis estático y Prettier para formato. Cuando un commit esté autorizado, sigue Conventional Commits, por ejemplo `docs: document engineering standards`.
- Registra las decisiones arquitectónicas en [ADR](adr/README.md) y mantén la evidencia del cambio en su especificación.
