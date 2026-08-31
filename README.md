# Néctar — Nuestros postres

Sitio de una sola página para la carta de postres de **Néctar**: portada con el logotipo y un menú con los 4 postres, descripción y precio.

## Archivos

```
index.html   → estructura de la página (portada + menú + cierre)
styles.css   → todos los estilos (no usa frameworks externos, solo Google Fonts)
```

No se usaron fotos recortadas del PDF/imagen original de la carta porque no estaban disponibles como archivos independientes. En su lugar, cada postre tiene un ícono de línea dibujado a mano (maracuyá, frutos rojos, merengue, crumble) que sigue el mismo estilo botánico del logo original. Si tienes fotos reales de cada postre, es fácil reemplazarlos:

1. Guarda las fotos en una carpeta `assets/` (por ejemplo `assets/maracuya.jpg`).
2. En `index.html`, cambia el bloque `<svg class="dish__icon">...</svg>` de cada postre por:
   ```html
   <img class="dish__icon" src="assets/maracuya.jpg" alt="Cheesecake de maracuyá">
   ```
3. En `styles.css`, dentro de `.dish__icon`, cambia `width`/`height` a algo mayor (por ejemplo `84px`) y añade `object-fit: cover; border-radius: 4px;` si quieres que se vean como fotos recortadas en círculo o cuadrado.

## Subir a GitHub

```bash
git init
git add .
git commit -m "Sitio de postres Néctar"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/TU-REPO.git
git push -u origin main
```

## Publicarlo gratis con GitHub Pages

1. En tu repositorio en GitHub, ve a **Settings → Pages**.
2. En "Source", elige la rama `main` y la carpeta `/ (root)`.
3. Guarda. En unos minutos tu sitio estará disponible en `https://TU-USUARIO.github.io/TU-REPO/`.

## Editar contenido

- **Precios y descripciones**: búscalos directamente en `index.html`, dentro de cada `<li class="dish">`.
- **Teléfonos de pedidos**: al final de `index.html`, en `<footer class="closing">`.
- **Colores**: al inicio de `styles.css`, en el bloque `:root` (variables `--maracuya`, `--frutos-rojos`, `--lima`, etc.).
