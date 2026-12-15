# Seguridad

## Credenciales y logs

- Mantén secretos fuera de Git, código fuente, frontend, documentación y artefactos de prueba. En el tramo ejecutable se excluirán los archivos locales con credenciales y se mantendrá un `.env.example` con nombres y valores ficticios.
- Trata `VITE_*` como configuración pública porque Vite la incorpora al código cliente. Usa en el navegador solo valores públicos y, cuando corresponda, la clave publicable de Supabase con políticas de acceso aplicadas. Restringe las claves secretas, `service_role` y las cadenas de conexión al servidor o a su entorno autorizado. [Variables de Vite](https://vite.dev/guide/env-and-mode.html#env-variables) · [Claves de Supabase](https://supabase.com/docs/guides/getting-started/api-keys)
- Registra en Pino los campos necesarios para diagnosticar un problema. Usa campos permitidos y redacción para credenciales, cabeceras de autorización, cookies y otros datos sensibles. Evita cuerpos y configuraciones completos. Verifica con valores ficticios que los logs y errores no los expongan.
- Si se detecta una credencial publicada, informa sin reproducir su valor y coordina la revocación o rotación. La limpieza del historial o de registros compartidos requiere autorización.

## Acceso, datos y entornos

- Valida datos externos con Zod antes de usarlos. Mantén separados los contratos HTTP y los modelos internos. Devuelve errores públicos que permitan actuar sin exponer detalles internos sensibles.
- Aplica autenticación y autorización en los límites de acceso. Usa mínimo privilegio y políticas de PostgreSQL o Storage según la vía de acceso. Comprueba los permisos del rol que usa Prisma y de los clientes de Supabase por separado.
- Versiona las migraciones y verifica en un entorno aislado los cambios de esquema, restricciones y permisos. Usa transacciones cuando una operación deba preservar varias modificaciones como una unidad.
- Usa datos sintéticos y credenciales locales de prueba. Solicita autorización antes de conectar un servicio operativo, aplicar operaciones destructivas o publicar cambios.

## Controles de repositorio y CI

El siguiente tramo verificará la exclusión de archivos de entorno privados y someterá el contenido a versionar a un escaneo de secretos. La herramienta de escaneo se elegirá con aprobación explícita si hace falta una dependencia adicional. GitHub Secret Protection estará sujeto al plan y a la visibilidad del remoto. El workflow usará permisos mínimos y evitará credenciales operativas. [Disponibilidad de escaneo en GitHub](https://docs.github.com/en/code-security/concepts/secret-security/about-alerts) · [Uso seguro de GitHub Actions](https://docs.github.com/en/actions/reference/security/secure-use)

Los casos de prueba y el estado de cada control figuran en [Pruebas y controles](testing.md#controles-automatizados).
