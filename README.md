# CV Digital y Página Personal — Gerardo Daniel López Montejo

Sitio estático (HTML + CSS + JS puro, sin dependencias de compilación) diseñado para previsualización local y publicación directa en **GitHub Pages** (`https://tibadeux.github.io`).

## Estructura
- `index.html` — Página principal con secciones de Perfil, Formación (incluyendo Licenciatura en Derecho UnADM y Doctorado en Geografía), Trayectoria, Proyectos Estratégicos, Publicaciones filtrables, Competencias y Contacto.
- `assets/css/style.css` — Diseño editorial cartográfico con modo claro/oscuro y hoja de estilos `@media print` para exportar el CV a PDF desde el navegador.
- `assets/js/main.js` — Cambio de tema, menú móvil y filtros de producción académica.

## Cómo previsualizar en local
En tu terminal, dentro de esta carpeta, ejecuta:

```bash
python3 -m http.server 8000
```

Luego abre `http://localhost:8000` en tu navegador.

## Cómo subir a GitHub Pages
1. Copia estos archivos a tu repositorio `tibadeux.github.io`.
2. Reemplaza el enlace de LinkedIn en `index.html` con tu URL exacta (y opcionalmente reemplaza el monograma `GL` por tu fotografía).
3. Haz `git add . && git commit -m "Actualiza CV digital" && git push origin main`.
