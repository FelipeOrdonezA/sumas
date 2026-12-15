# Pruebas y controles

El Hito 0.1 define los controles y sus casos de fallo. Todos los controles del monorepo descritos aquí están **diseñados y pendientes de activación**. La evidencia del hito documental, incluido Archify, se registra en [la revisión de inicialización](../specs/001-initialization/review.md).

## Controles automatizados

| Control | Mecanismo propuesto | Evidencia requerida para activarlo |
| --- | --- | --- |
| Dirección de dependencias e imports | ESLint restringe imports directos. Una comprobación del grafo con la API de TypeScript resuelve aliases, rutas relativas, imports de tipos y reexportaciones. Aplica la matriz de [arquitectura](architecture.md#backend) sobre los destinos resueltos. Los destinos internos que el analizador no pueda resolver requieren corrección o una excepción justificada. | Una dependencia de dominio a Prisma, una de presentación a infraestructura y una importación desde web a internals de API fallan. Verificar rutas relativas y aliases. Un caso permitido de composición pasa. |
| Ciclos | Detecta ciclos entre archivos y entre módulos del repositorio a partir del grafo resuelto. Incluye dependencias de tipo y reporta la ruta circular. | Un ciclo de ejemplo que combine alias o reexportación falla indicando sus participantes. Un grafo acíclico pasa. |
| TypeScript estricto | Ejecuta `tsc --noEmit` con `strict` efectivo en cada aplicación. | Una asignación incompatible o un parámetro implícitamente `any` falla. |
| Convenciones | ESLint comprueba `any` explícito y nombres de identificadores. Una comprobación de rutas aplica `kebab-case` al código propio y permite nombres obligatorios de las herramientas. Idioma y utilidad de comentarios se comprueban en revisión. | Un `any` explícito, un identificador fuera de convención y un archivo propio fuera de `kebab-case` fallan en su comprobación correspondiente. |
| Formato | Prettier en modo comprobación, con el alcance explícito sobre archivos propios. | Un archivo de ejemplo con desajuste de formato falla. Los artefactos generados y las copias de terceros quedan fuera del alcance de formato. |
| Credenciales | Ignora archivos locales privados, escanea el contenido candidato a versionarse y verifica la redacción de Pino y la superficie pública de Vite. | Un archivo de entorno privado o un token ficticio que coincida con el detector activan el fallo correspondiente. Un marcador privado de prueba no aparece en el log ni en el bundle web. La configuración pública esperada se conserva. |
| Pruebas y compilación | GitHub Actions repite instalación con lockfile congelado, tipos, lint, formato, arquitectura, secretos, suites aplicables y compilación. | Las mismas verificaciones se pueden ejecutar localmente. Un fallo de prueba o compilación deja el job en rojo. Registrar la ejecución remota cuando esté autorizada. |

El analizador de arquitectura debe comprobar los destinos resueltos. Las reglas sobre texto de imports sirven para dar feedback inmediato y no cubren por sí solas aliases ni ciclos. [Restricción de imports en ESLint](https://eslint.org/docs/latest/rules/no-restricted-imports)

## Pruebas automatizadas

- Usa Vitest para reglas de dominio, casos de uso y pruebas de integración. Las pruebas HTTP de Fastify deben demostrar validación, serialización y correspondencia con el documento OpenAPI. Usa adaptadores de prueba o servicios locales según el límite que se deba verificar.
- Usa Playwright para recorridos de navegador cuando existan. En el arranque técnico, comprueba una pantalla base con datos sintéticos. Para funcionalidades posteriores, prueba también los estados y recorridos relevantes de cada especificación.
- Valida las migraciones versionadas en PostgreSQL aislado. La propuesta inicial es usar una instancia efímera en Compose y reservar las pruebas de Supabase Auth y Storage para cuando sus adaptadores entren en alcance.
- Antes de dar una comprobación por verificada, registra comando, entorno, resultado y evidencia reproducible. Distingue controles diseñados, implementados y verificados. Una prueba que aún no aplica conserva ese estado en la revisión.
