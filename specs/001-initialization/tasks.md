# Tareas del Hito 0.1

| ID | Trabajo | Depende de | Evidencia | Estado |
| --- | --- | --- | --- | --- |
| T01 | Inspeccionar Git, manifiesto, archivos locales y referencias de Notion. | Ninguna. | [Plan](plan.md) y [revisión](review.md). | Completada. |
| T02 | Crear instrucciones, README, guías, ADR y documentos SDD. | T01. | [README](../../README.md) y [aceptación](acceptance.md). | Completada. |
| T03 | Verificar Archify y documentar su uso en el proyecto. | T01. | [SDD](../../docs/sdd.md#archify) y [revisión](review.md). | Completada. |
| T04 | Especificar verificaciones automáticas, casos de fallo y activación. | T02. | [Controles](../../docs/testing.md#controles-automatizados). | Completada. |
| T05 | Revisar archivos, alcance y evidencia para aceptación. | T02, T03 y T04. | [Revisión](review.md). | Completada. |
| T06 | Aprobar el resultado documental. | T05. | [Aceptación](acceptance.md). | Completada. |
| T07 | Incorporar el ajuste metodológico solicitado después del cierre y revisar la coherencia de las referencias. | T06. | [Revisión del ajuste](review.md#ajuste-metodológico-posterior-al-cierre). | Completada. |

## Activación en el siguiente tramo del Hito 0

Estas tareas están propuestas y requieren el plan de ejecución del siguiente tramo.

| ID | Trabajo | Depende de | Evidencia esperada |
| --- | --- | --- | --- |
| A01 | Fijar Node y pnpm, crear workspace privado y lockfile, preparar base de API y web y verificar compatibilidad de herramientas y contratos. | Aprobación del siguiente tramo. | Instalación reproducible y comandos de arranque y compilación. |
| A02 | Configurar TypeScript estricto, ESLint, Prettier y comprobación de nombres de rutas. | A01. | Casos conformes y casos de fallo por tipos, nombres y formato. |
| A03 | Aplicar restricciones entre capas, cruces de módulos y detección de ciclos. | A01 y A02. | Fixtures positivos y negativos que incluyan aliases, reexportaciones y ciclos. |
| A04 | Preparar Compose y configuración ficticia, elegir el control de secretos y verificar logs y configuración pública. | A01. | Entorno aislado, migración de prueba y comprobaciones de credenciales y redacción. |
| A05 | Establecer pruebas unitarias, de integración, contrato HTTP y navegador. | A01 y A04. | Vitest y Playwright con escenarios sintéticos verificables. |
| A06 | Ejecutar los controles, pruebas y compilación en GitHub Actions. | A02, A03, A04 y A05. | Resultado de la ejecución autorizada y demostración de que una comprobación fallida bloquea el job. |

Las condiciones de fallo detalladas están en [Pruebas y controles](../../docs/testing.md#controles-automatizados).
