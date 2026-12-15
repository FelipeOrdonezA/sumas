# 0001 — Arquitectura y estándares de ingeniería

- **Estado** · Aprobada en Notion mediante DC-117.
- **Registro en el repositorio** · 2026-12-15.
- **Especificación** · [Hito 0.1](../../specs/001-initialization/spec.md).

## Contexto

Sumas está en fase inicial y necesita límites claros dentro del código, una forma reproducible de trabajar y verificaciones que permitan evolucionar cada funcionalidad. El registro DC-117 confirma la arquitectura, pnpm Workspaces y las convenciones aplicables desde el Hito 0.

## Decisión

Usar un monolito modular en un monorepo con pnpm Workspaces. Organizar Fastify por funcionalidades, aplicar arquitectura hexagonal ligera y componer las dependencias de manera explícita. Organizar React por funcionalidades. Mantener contratos schema-first, TypeScript estricto, análisis estático, pruebas y SDD.

[Arquitectura](../architecture.md), [convenciones](../conventions.md) y [SDD](../sdd.md) detallan la aplicación de la decisión. Archify se adopta como herramienta de apoyo conforme a DC-115.

## Alternativas

La línea base excluye microservicios, CQRS, Event Sourcing, DDD táctico completo y contenedores complejos de inyección de dependencias para mantener la PoC simple. Nx se reevaluará después del primer hito funcional según DC-114. Graphify queda diferido hasta que exista una necesidad objetiva según DC-116.

## Consecuencias

Las dependencias entre capas y módulos deben respetar interfaces públicas y comprobaciones de ciclo. Los contratos HTTP pueden evolucionar con validación y revisión explícitas. La configuración específica de las herramientas debe verificar compatibilidad en el tramo de arranque. Los controles se consideran activos cuando su implementación y evidencia queden registradas.

[Estándares de ingeniería](https://app.notion.com/p/4372a49f6c61818ab2ccd2dcdad092ec) · [Registro de decisiones de Notion](https://app.notion.com/p/4362a49f6c61810c868feccaf4ab3284)
