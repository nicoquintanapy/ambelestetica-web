# ambel.com.py

Página pública de AMBEL. Por ahora, "en construcción". Es HTML y CSS, sin dependencias ni compilación.

- Todo lo que se publica está en `public/`.
- Cloudflare Pages publica solo cada cambio en `main`. Sin comando de compilación; carpeta de salida: `public`.
- `public/_headers` lleva las cabeceras de seguridad.
- **Mientras esté en construcción no se indexa:** `noindex` en `public/index.html` y `X-Robots-Tag` en `public/_headers`. Al publicar la página definitiva hay que quitar los dos, y dejar sin indexar solo `pages.dev`.

El sistema de gestión, AMBEL 360, es otro proyecto. Acá no va nada de pacientes.
