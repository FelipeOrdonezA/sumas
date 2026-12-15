# Especificación del Hito 0.1

## Objetivo

Establecer las instrucciones, estándares y estructura documental que gobernarán el desarrollo de Sumas. Quien continúe el proyecto debe poder identificar las reglas obligatorias, el flujo para cambiar requisitos y las verificaciones exigidas desde el arranque técnico.

## Requisitos

| ID | Resultado |
| --- | --- |
| R1 | Crear las instrucciones raíz y por aplicación, un README y las guías de arquitectura, convenciones, seguridad, pruebas, diseño y SDD. Mantener cada regla operativa enlazada a su guía de referencia. |
| R2 | Incorporar el registro de ADR y los cinco documentos de la plantilla SDD y de esta inicialización. Trazar las decisiones aprobadas hasta Notion. |
| R3 | Verificar la copia local de Archify y documentar su utilización, configuración en Codex y procedimiento oficial de instalación. |
| R4 | Diseñar controles de dependencias, imports, ciclos, tipado, convenciones, formato, credenciales y pruebas. Definir casos de fallo y tareas de activación. |
| R5 | Conservar el trabajo previo, registrar evidencia y presentar el resultado a aprobación humana. |

## Alcance y restricciones

El alcance aprobado es documental e incluye el diagnóstico de Archify en el entorno local. El siguiente tramo del Hito 0 comprende la creación del workspace ejecutable, las bases de API y web, Docker Compose, persistencia aislada, suites de pruebas y activación de CI.

La autorización inicial de la entrega fue documental y excluía funcionalidades de negocio, altas de dependencias, datos reales, operaciones destructivas, conexiones a servicios operativos, commits y publicaciones. El commit de la entrega original se autorizó después de la aceptación. Graphify requiere una necesidad objetiva para reconsiderar su uso y Nx se reevaluará después del primer hito funcional.

## Referencias y trazabilidad

[Estándares aprobados](https://app.notion.com/p/4372a49f6c61818ab2ccd2dcdad092ec) · [Hito 0](https://app.notion.com/p/4362a49f6c6181b3be6be0e4076261b5) · [ADR-0001](../../docs/adr/0001-arquitectura-y-estandares.md)

[Plan](plan.md) · [Tareas](tasks.md) · [Revisión](review.md) · [Aceptación](acceptance.md)
