# Mega ofertas 24/7

Web estática en español con Astro. Consulta [BLOG.md](BLOG.md) para añadir entradas y [AGENTS.md](AGENTS.md) para seguir las reglas del proyecto.

## Desarrollo

Usa Node.js 24.

```sh
npm ci
npm run dev
```

Ejecuta `npm run build` para generar el HTML y los recursos en `dist/`. Ejecuta `npm run preview` para comprobar la compilación.

## Publicación en Cloudflare Pages

En **Workers & Pages**, crea un proyecto **Pages** con integración de Git y selecciona el repositorio de GitHub. Configura la rama de producción `main`, el comando `npm run build` y la carpeta de salida `dist`. Deja la raíz en el directorio del repositorio. Después de conectar el repositorio, los commits nuevos en `main` activan despliegues de producción.

[Configuración oficial de compilación de Cloudflare Pages](https://developers.cloudflare.com/pages/configuration/build-configuration/).
