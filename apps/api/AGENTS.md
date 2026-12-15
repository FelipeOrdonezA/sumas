# Instrucciones para la API

- Organiza el backend por funcionalidades en `src/modules`. Crea cada capa cuando tenga una responsabilidad concreta. Aplica la [matriz de dependencias](../../docs/architecture.md#backend).
- Mantén `domain` independiente de frameworks, persistencia y transporte. Define casos de uso y puertos internos en `application` cuando un caso de uso necesite cruzar un límite.
- Implementa repositorios y adaptadores en `infrastructure`. Inyecta las implementaciones explícitamente desde la composición de Fastify. Mantén las rutas de `presentation` delgadas y accede a otros módulos por sus contratos públicos.
- Valida entradas externas con Zod y define contratos HTTP bajo `/api/v1` mediante OpenAPI. Mantén los modelos internos fuera del contrato HTTP. Usa Pino para logs estructurados y aplica las reglas de redacción.
- Persiste fechas en UTC y versiona las migraciones de Prisma. Revisa permisos, integridad y transacciones antes de modificar persistencia. Aplica la [estrategia de pruebas](../../docs/testing.md#pruebas-automatizadas).
