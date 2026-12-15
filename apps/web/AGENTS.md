# Instrucciones para la web

- Organiza la aplicación en `src/features` y separa componentes de presentación, hooks, acceso a datos y contratos según su responsabilidad.
- Consume la API por sus contratos públicos. Mantén las invariantes de negocio en el servidor. Las validaciones de interacción del formulario pueden mejorar la experiencia, sin convertirse en la autoridad sobre el dato.
- Reutiliza componentes conforme al [sistema de diseño](../../docs/design-system.md). Escribe la interfaz en español y considera estados de carga, error, vacío y éxito donde correspondan.
- Trata la configuración expuesta por Vite como pública. Mantén claves privadas en el servidor y presenta fechas en `America/Bogota`.
- Usa pruebas unitarias o de integración para comportamiento aislado y Playwright para recorridos de usuario que justifiquen una prueba de navegador.
