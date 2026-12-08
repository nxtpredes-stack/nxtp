---
name: mega-web-astro
description: Mantiene la web estática de Mega Ofertas 24/7 cuando se cambien rutas, componentes, estilos, plantillas, SEO técnico, rendimiento o configuración de Astro y Cloudflare Pages.
---

# Web estática

1. Empieza por `README.md`, `package.json` y el punto de entrada afectado en `src/`. Reutiliza `src/layouts/Base.astro` y los componentes existentes cuando encajen. Conserva rutas públicas, metadatos y navegación por teclado al modificar sus plantillas.
2. Mantén el HTML estático y añade JavaScript cliente solo cuando la interacción lo requiera. Para rutas del blog, conserva la exclusión de borradores del listado y de la generación de rutas.
3. Ejecuta el build y revisa las rutas afectadas en `dist/` o con el comando de preview. Si cambia la interfaz, comprueba el flujo afectado a ancho móvil y escritorio. Si cambia el SEO técnico, comprueba el HTML generado.
4. Al modificar el despliegue, contrasta la configuración con `README.md` y la documentación del proveedor. Somete cambios a revisión en una rama de trabajo y verifica la vista previa cuando esté disponible.
