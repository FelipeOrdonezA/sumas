# Plan del Hito 0.1

## Aprobación y línea base

El 2026-12-15 el usuario aprobó en el chat ejecutar el Hito 0.1 documental y verificar Archify. La referencia local de `main` y `origin/main` era `8ea9c4f`. El repositorio ya tenía Git, un manifiesto inicial sin seguimiento, las dos skills locales de Archify y artefactos previos de documentación. La decisión DC-117 de Notion confirma pnpm Workspaces y sustituye su estado anterior de propuesta.

## Secuencia

1. Capturar el estado Git y el inventario de archivos preexistentes.
2. Preparar las instrucciones, guías y ADR junto con los documentos SDD.
3. Verificar Archify localmente y documentar el resultado y el flujo de uso.
4. Definir controles y casos de fallo, y asignar su activación al tramo ejecutable.
5. Revisar el alcance, los enlaces y la conservación de archivos. Presentar el resultado a aprobación humana.

## Dependencias y decisiones abiertas

- Fijar versiones al crear el workspace. El entorno observado tiene Node 26 y la línea base propuesta para Prisma 7 es Node 24 LTS. Falta verificar disponibilidad de pnpm y Docker Compose en el entorno que ejecutará el arranque.
- Validar el puente entre Fastify, Zod y OpenAPI, la conexión de migraciones y de runtime de Prisma, y los navegadores admitidos por el frontend.
- Confirmar la visibilidad del remoto y la estrategia de escaneo de secretos antes de activar CI. Revisar la portabilidad y licencias de los artefactos y copias locales antes de decidir si se versionan.

El detalle de ejecución y sus dependencias está en [tareas](tasks.md). La [revisión](review.md) y la [aceptación](acceptance.md) recogen la evidencia y el estado del cierre.

## Ajuste metodológico posterior al cierre

El 2026-12-15 el usuario solicitó incorporar las nuevas reglas de trabajo a [AGENTS.md](../../AGENTS.md) y al [manual SDD](../../docs/sdd.md). El ajuste se ejecuta como una unidad documental T07. Se revisan las referencias afectadas y se conserva el registro de aceptación de la entrega original. La implementación del Hito 0.2 queda fuera del alcance de T07.
