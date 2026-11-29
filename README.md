# ¿Quién no me sigue? · Instagram

App web gratuita y privada para ver quién no te sigue de vuelta en Instagram.
Todo se procesa en el navegador: no pide contraseña, no se conecta a Instagram
ni a ningún servidor. Es una PWA instalable y funciona sin internet.

## Cómo se usa

1. Descarga tus datos de Instagram:
   Configuración → Tu información y permisos → **Exportar tu información**
   → "Followers and following", **formato JSON**, **All time (Todo el tiempo)**.
2. Descomprime el ZIP y busca la carpeta `followers_and_following`.
3. Abre la app y sube `followers_1.json` y `following.json`.

## Correr en local

No necesita instalar nada ni compilar (usa React por CDN). Solo sírvelo con un
servidor estático porque el Service Worker (modo offline) requiere http://, no file://.

Opción 1 — con Python (ya viene en Mac):
```bash
cd quien-no-me-sigue
python3 -m http.server 5173
```
Luego abre: http://localhost:5173

Opción 2 — con la extensión "Live Server" de VS Code:
clic derecho en `index.html` → "Open with Live Server".

## Subir a GitHub

```bash
cd quien-no-me-sigue
git init
git add .
git commit -m "App: quien no me sigue en Instagram"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/TU_REPO.git
git push -u origin main
```

## Desplegar en Netlify

Opción A (sin comandos):
- Entra a netlify.com → "Add new site" → "Import an existing project"
- Conecta tu cuenta de GitHub y elige el repo.
- Build command: (déjalo vacío)
- Publish directory: `.` (la raíz)
- Deploy.

Opción B (arrastrar y soltar):
- En netlify.com entra a "Sites" y arrastra la carpeta `quien-no-me-sigue`
  completa a la zona de "Drag and drop". Listo, te da una URL pública.

## Archivos

- `index.html` — la app (React por CDN, un solo archivo).
- `manifest.webmanifest` — hace que sea instalable como PWA.
- `sw.js` — service worker para funcionar sin internet.
- `icon.svg` — ícono de la app.
- `netlify.toml` — configuración de despliegue.

No afiliado a Instagram ni a Meta.
