# APK Install Hub — QA (GitHub Pages)

Sitio estático con enlaces directos a APKs de QA (Leap).

## Publicar en GitHub Pages (desde `main`)

1) Crear repositorio **público** (ej: `apk-install-hub`).
2) Subir estos archivos al **root** del repo: `index.html` y `README.md`.
3) Ir a **Settings → Pages** y configurar:
   - **Source**: `Deploy from a branch`
   - **Branch**: `main` y **/ (root)`
4) Guardar. La web quedará en:
   `https://TU_USUARIO.github.io/apk-install-hub/`

## Actualizar el sitio

- Editar `index.html` y hacer `git push` a `main`.  
- Pages redeploya automáticamente y mantiene la **misma URL**.

## Opcional

- Dominio propio: agregar **CNAME** en `Settings → Pages` y un archivo `CNAME` con el dominio.
- Preview por PR: usar ramas y pull requests (Pages puede desplegar desde `main` o desde GitHub Actions).
