# Portfolio · Francisco Cariati Lemos

Web personal (IPE II) lista para publicar con **GitHub Pages**. HTML, CSS y JavaScript sin dependencias.

## Archivos
- `index.html` — la web: inicio, sobre mí (storytelling + DAFO), Kernix Academy, currículum (CV completo + PDF, CV visual, vídeo currículum), proyectos y contacto.
- `cv.pdf` — tu CV tradicional en A4.
- `foto.jpg` — tu foto (recortada) para la portada.
- `video-cv.mp4` y `video-poster.jpg` — tu vídeo currículum y su imagen de portada.
- `logo.svg` — logo FC (también es el favicon).

## Publicarla en GitHub Pages
1. En GitHub crea un repositorio **público** llamado `cariatifran-debug.github.io`.
2. Pulsa **Add file → Upload files** y sube los 7 archivos (index.html, cv.pdf, foto.jpg, logo.svg, video-cv.mp4, video-poster.jpg, README.md) de esta carpeta. Pulsa **Commit changes**.
3. Ve a **Settings → Pages** y en *Source* elige **Deploy from a branch**, rama `main`, carpeta `/ (root)`. Guarda.
4. En 1–2 minutos la web estará en `https://cariatifran-debug.github.io`.

## Lo que falta poner
- **LinkedIn**: en `index.html` pon la URL de tu perfil en `const LINKEDIN='';` (al principio del script). La tarjeta de LinkedIn aparece sola en Contacto.
- **Email profesional** (opcional): si te creas uno tipo `nombre.apellido@...`, cambia `cariatifran@gmail.com` en `index.html`.
