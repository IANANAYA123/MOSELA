# MOSELA Catálogo (HTML/CSS/JS)

Despliegue rápido en GitHub Pages:

## Opción A: desde la raíz (recomendado)
1. Sube todo el contenido del proyecto a tu repositorio.
2. En Settings → Pages, elige Source: `Deploy from a branch` y selecciona `main` / `/ (root)`.
3. Guarda y espera a que el sitio quede disponible.

## Opción B: usando `/docs`
1. Este proyecto incluye `docs/index.html` que carga la app desde la raíz.
2. En Settings → Pages, elige `main` / `/docs`.
3. Publica y espera a que se propague.

Notas:
- Se incluye `.nojekyll` para desactivar el procesado de Jekyll.
- Las imágenes se resuelven automáticamente con `window.ASSET_BASE` si se usa `/docs`.
- Edita `app.js` para añadir/ajustar productos y variantes.
