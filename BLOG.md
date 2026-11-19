# Publicar en el blog

Crea un archivo Markdown por artículo dentro de `src/content/blog/`. El nombre del archivo determina la URL. Por ejemplo, `mi-guia.md` se publica en `/blog/mi-guia/`.

```yaml
---
title: "Título de la guía"
description: "Resumen del artículo."
category: "Comparar precios"
date: 2026-11-19
draft: true
---
```

Escribe el artículo debajo del encabezado. Cuando esté revisado, cambia `draft` a `false`, ejecuta `npm run build` y comprueba la página con `npm run preview`. Los borradores se excluyen del listado y de las rutas públicas.
