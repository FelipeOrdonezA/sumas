# Arquitectura

Sumas adopta un monolito modular en un monorepo con pnpm Workspaces. La API concentra los casos de uso y la web accede a ellos mediante contratos HTTP. Se aplican SOLID, KISS, DRY, YAGNI, separación de responsabilidades, decisiones explícitas y composición sobre herencia. El alcance de la PoC excluye microservicios, CQRS, Event Sourcing, DDD táctico completo y contenedores complejos de inyección de dependencias.

## Backend

Organiza la API por funcionalidades bajo `apps/api/src/modules`. Introduce una capa cuando resuelva una necesidad concreta.

| Origen | Dependencias permitidas | Responsabilidad |
| --- | --- | --- |
| `domain` | Código del propio dominio. | Entidades, reglas e invariantes. |
| `application` | Dominio y contratos internos de su módulo. | Casos de uso y puertos para persistencia e integraciones. |
| `infrastructure` | Contratos de aplicación, dominio y bibliotecas externas necesarias. | Repositorios, persistencia y adaptadores. |
| `presentation` | API de aplicación de su módulo y bibliotecas de transporte o validación. | Rutas, controladores y contratos HTTP. |
| Composición | Puntos de entrada y adaptadores que ensambla. | Registro de plugins Fastify e inyección explícita de dependencias. |

Las columnas describen dependencias entre capas. Los archivos de una misma capa pueden colaborar dentro de su módulo. Los cruces entre módulos pasan por sus interfaces públicas y deben mantener el grafo acíclico. La composición se mantiene fuera de las capas internas. Usa Repository, Adapter y Use Case cuando aclaren los límites y permitan sustituir dependencias.

## Frontend

Organiza React bajo `apps/web/src/features` con Vite. Una funcionalidad agrupa su presentación, hooks y acceso a datos. Los contratos y los componentes reutilizables se extraen cuando tienen consumidores claros. Las funcionalidades consumen las entradas públicas de otras funcionalidades y comparten componentes sin depender de sus detalles internos. El backend es la autoridad sobre las reglas de negocio.

La frontera web–API es OpenAPI bajo `/api/v1`. Cualquier paquete compartido futuro debe exponer una interfaz deliberadamente pública y libre de dependencias privadas del servidor.

## Servicios y límites

- Prisma accede a PostgreSQL mediante adaptadores de infraestructura. Supabase proporciona PostgreSQL, Auth y Storage. Los permisos de la aplicación se comprueban en los límites que procesan operaciones y la conexión de Prisma usa un rol acorde con sus necesidades.
- Zod valida datos externos y los contratos HTTP se mantienen separados de los modelos internos. Fastify usa Pino para logs estructurados.
- Docker y Docker Compose permitirán reproducir dependencias locales. Las pruebas del tramo ejecutable usarán datos sintéticos y un entorno aislado.

## Compatibilidad para el siguiente tramo

Node 24 LTS y Prisma 7 son la base propuesta. Se fijarán el parche de Node, la versión de pnpm y el lockfile después de validar el conjunto de dependencias en Windows y en CI. Prisma 7 requiere ESM y un adaptador de base de datos. El manifiesto raíz conservará sus metadatos al convertirse en manifiesto privado del workspace. Se decidirá el modo de módulos de cada aplicación y se retirarán los campos de arranque ficticios cuando existan comandos reales. [Requisitos de Prisma 7](https://www.prisma.io/docs/orm/v7/reference/system-requirements) · [Cambios de Prisma 7](https://www.prisma.io/docs/guides/upgrade-prisma-orm/v7) · [Workspace de pnpm](https://pnpm.io/workspaces)

La propuesta es definir los esquemas de ruta antes de su implementación y verificar que validación, serialización y OpenAPI coincidan. La elección de integraciones entre Fastify, Zod y OpenAPI depende de una prueba de compatibilidad. Se documentará la conexión de migraciones en `datasource.url` de `prisma.config.ts` y la de ejecución en el adaptador, con permisos separados. La selección de conexión directa, pooler de sesión o pooler transaccional depende del entorno y del uso. [Proveedores de tipos de Fastify](https://fastify.dev/docs/latest/Reference/Type-Providers/) · [Configuración de Prisma 7](https://www.prisma.io/docs/orm/v7/reference/prisma-config-reference) · [Prisma con Supabase](https://supabase.com/docs/guides/database/prisma)

La aprobación de arquitectura y stack está registrada en [ADR-0001](adr/0001-arquitectura-y-estandares.md). Las reglas automatizadas y su activación se describen en [Pruebas y controles](testing.md).
