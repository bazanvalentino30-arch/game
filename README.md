# SEX&CITY

Sitio de presentación y tienda informativa de **SEX&CITY**, un videojuego independiente de mundo abierto ambientado en una versión ficticia de San Rafael, Mendoza.

## Publicar gratis con Cloudflare Pages

El repositorio está preparado para alojar el sitio estático desde la raíz:

- Repositorio: https://github.com/bazanvalentino30-arch/game
- Rama de producción: `main`
- Directorio de salida: `.`
- Archivo de entrada: `index.html`
- Comando de compilación: `exit 0` (no necesita compilación)

Para conectarlo, una persona adulta responsable debe iniciar sesión en Cloudflare, abrir **Workers & Pages**, crear una aplicación de **Pages** e importar el repositorio `bazanvalentino30-arch/game`. Luego debe elegir la rama `main`, indicar `exit 0` como comando de compilación y `.` como directorio de salida.

Cloudflare asignará un subdominio `*.pages.dev` al proyecto al completar el primer despliegue. Se puede intentar usar `sexandcity` como nombre del proyecto, pero su disponibilidad se confirma recién al crearlo.

## Archivos de publicación

- `_headers`: cabeceras HTTP básicas de seguridad y caché para el favicon.
- `404.html`: página de error personalizada.
- `robots.txt`: permite que los buscadores rastreen el sitio.

## Estado del proyecto

El videojuego está en desarrollo. Los precios y las ediciones mostrados son referencias sujetas a cambios. La página no procesa pagos ni solicita datos financieros; las compras no están habilitadas.

## Tecnologías

HTML, CSS y JavaScript puro. No requiere dependencias ni compilación.
