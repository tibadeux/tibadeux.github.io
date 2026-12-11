# Archivos para tu plantilla Jekyll (`academicpages`)

Esta carpeta contiene los archivos de contenido y configuración listos para integrar en tu repositorio `tibadeux.github.io` (basado en la plantilla `academicpages` que tienes respaldada en Google Drive), **sin modificar ni borrar** tu diseño estático ubicado en `../cv-digital-tibadeux/`.

## Cómo usarlos

1. Clona o abre tu repositorio `tibadeux.github.io` (o la copia de `academicpages` de tu Drive).
2. Copia y reemplaza los siguientes archivos y carpetas desde esta carpeta:
   - `_config.yml`
   - `_data/navigation.yml`
   - `_pages/about.md`
   - `_pages/cv.md`
   - `_publications/` (reemplaza los ejemplos de `academicpages` por estos `.md`)
   - `_portfolio/` (reemplaza los ejemplos por estos `.md`)
   - `_teaching/` (reemplaza los ejemplos por estos `.md`)
   - `_talks/` (reemplaza los ejemplos por estos `.md`)
3. Asegúrate de que tu foto `images/profile.png` siga en la carpeta `images/` del repositorio.
4. Sube los cambios a GitHub (`git add . && git commit -m "Actualiza CV y perfil" && git push`) o previsualiza en local con:

```bash
bundle exec jekyll serve
```
