# Mega Ofertas 24/7

Sitio editorial en español para comparar el coste final de una compra, detectar descuentos engañosos y decidir cuándo merece la pena comprar. El blog publica guías y la portada reserva un espacio para ofertas verificadas. Confirma la monetización y las integraciones con el repositorio o el usuario antes de darles por existentes.

- Usa Node.js 24 y Astro con salida estática. Sigue `BLOG.md` para el contenido de `src/content/blog/` y `README.md` para desarrollo y publicación.
- Mantén cambios acotados y commits descriptivos. Guarda credenciales en el gestor de secretos del proveedor, fuera del repositorio.
- Comprueba precio final, tienda y disponibilidad antes de publicar una oferta. Identifica los enlaces de afiliación cuando se usen.
- Ejecuta `npm ci` cuando falten dependencias o cambie el lockfile. Ejecuta `npm run build` antes de subir cambios. Cloudflare Pages usa `main` para producción y sirve `dist/`.

## Contexto y tokens

- Usa la skill de `.agents/skills/` que cubra la tarea. Carga una segunda solo si hay otro flujo que resolver. Lee los archivos de referencia cuando hagan falta.
- Empieza por `git status --short`, `rg --files` y búsquedas dirigidas. Abre los fragmentos y archivos necesarios para la tarea, omitiendo dependencias, compilados y lockfiles salvo que sean relevantes.
- Reutiliza resultados del turno y valida primero el área afectada. En herramientas, pide salidas acotadas y extrae el error y su contexto cuando falle un comando.
- Responde en español. Resume lo entregado, la verificación y cualquier bloqueo. Evita repetir el encargo, los diffs completos y los logs de compilación.
