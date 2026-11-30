# Fit Life Chef — Sitio en Netlify

HTML/CSS/JS sencillo, sin paso de compilación. El directorio de publicación es la raíz del sitio (`.`).

## Despliegue — Netlify Drop (lo más rápido)
1. Comprime el contenido de esta carpeta (no la carpeta en sí) para que `index.html` quede en el nivel superior, o arrastra la carpeta.
2. Ve a https://app.netlify.com/drop y arrastra la carpeta o el zip.
3. Netlify te dará un enlace `*.netlify.app`. Prueba todas las páginas de recetas desde ese enlace.

## Despliegue — GitHub (recomendado para actualizaciones)
1. Crea un repositorio nuevo en GitHub, p. ej. `fitlifechef-site`, y sube estos archivos (o haz `git push` con ellos).
2. En Netlify: Add new site → Import an existing project → GitHub → elige el repositorio.
3. Ajustes de compilación: Build command — déjalo en blanco. Publish directory — `.`
4. Despliega. Cada `git push` futuro vuelve a desplegar automáticamente.

## Dominio personalizado — fitlifechef.com
1. En Netlify: Site settings → Domain management → Add a domain → `fitlifechef.com` (y `www.fitlifechef.com`).
2. Netlify mostrará los registros DNS. En tu registrador de dominio, agrégalos:
   - Para el dominio principal: el registro o registros A que muestre Netlify, o un registro ALIAS/ANAME que apunte a tu sitio de Netlify si tu registrador lo admite.
   - Para `www`: un CNAME que apunte a la dirección de tu sitio de Netlify (`<your-site>.netlify.app`).
3. Espera a que el DNS se propague (normalmente minutos, hasta 24 horas) y luego comprueba que https://fitlifechef.com/ cargue. Netlify provisiona HTTPS automáticamente.
4. Nota: fitlifechef.com no resolvía cuando se comprobó el 2026-11-23, así que confirma que el dominio esté registrado y que su DNS esté bajo tu control antes de apuntarlo aquí.

## Estructura
- `/index.html` inicio, `/recipes/` todas las recetas, `/categories/<slug>/` 8 categorías,
  `/recipes/<slug>/` 21 páginas de recetas, `/this-week/` calendario de la semana de lanzamiento, `/about/`
- `/styles.css`, `/main.js`, `/images/` (fotos de comida JPG, generadas en nov 2026 — sustitúyelas por fotos reales de comida con los mismos nombres de archivo si lo prefieres)
- `/sitemap.xml`, `/robots.txt`, `/netlify.toml`

## Nutrición
Calculada por porción a partir de los ingredientes listados, con valores de referencia de USDA FoodData Central
(https://fdc.nal.usda.gov/). Cálculos, no análisis de laboratorio.
