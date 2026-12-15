# Sistema de diseño

## Lineamientos aprobados

La aplicación se diseña para escritorio, en español, con tema claro y una interfaz administrativa compacta. La navegación principal permanece visible en una barra lateral. Para las vistas de conversación previstas, usa un patrón de lista y detalle con una identidad visual propia, consistente con el resto de Sumas.

Cuando su especificación funcional lo requiera, las vistas incluirán filtros por grupo, fecha, tipo y estado, orden de mensajes, ampliación de imágenes y actualizaciones sin recargar. El Hito 0.1 documenta estos lineamientos. Las pantallas pertenecen a sus especificaciones posteriores.

Usa Tailwind CSS y shadcn/ui para la implementación. Reutiliza componentes con foco visible, navegación por teclado, contraste suficiente y mensajes en español. Define los estados de carga, error, vacío y éxito para las acciones que los necesiten. Trata los estilos de componentes como parte del código fuente de la web.

## Propuestas por validar

La línea base propone Inter o la tipografía sans-serif del sistema, una escala de espaciado de 4 px y radios de 6 a 8 px. También propone Lucide para iconos y una paleta clara basada en azul y grises. Los tokens, wireframes y cualquier dependencia de iconos se decidirán antes de adoptarlos.

La propuesta técnica para el siguiente tramo es Tailwind 4 con la integración de Vite de shadcn/ui. Confirma los navegadores objetivo y mantén los aliases de TypeScript y Vite alineados. [Sistema de diseño en Notion](https://app.notion.com/p/4362a49f6c61810b977be065bc94cf3a) · [shadcn/ui con Vite](https://ui.shadcn.com/docs/installation/vite) · [Compatibilidad de Tailwind](https://tailwindcss.com/docs/compatibility)
