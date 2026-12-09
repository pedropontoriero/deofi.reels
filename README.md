# Fábrica de reels · deofi

Aplicación web para automatizar la edición de reels verticales (9:16) que publicitan un espacio de **coworking + estudio fotográfico**. Funciona completa en el navegador: no necesita servidor, ni instalación, ni subir videos a ningún lado.

## Qué hace

- **4 plantillas**: *Recorrido 2 en 1*, *Un día en el cowork*, *Estudio fotográfico* y *Promo o fechas libres*.
- **Escenas automáticas**: gancho → clips con textos (a partir de los servicios y el equipamiento cargados) → precios → cierre con logo y llamado a la acción.
- **Recorte vertical automático**: acepta videos y fotos verticales u horizontales, y cada clip tiene un control de encuadre.
- **Cortes al ritmo**: cargás una canción y el BPM (o lo marcás tocando el botón al ritmo), y la duración de cada escena se ajusta a los golpes.
- **Kit de marca**: colores, tipografía (Archivo, Anton, DM Serif), estilo de texto (caja, contorno o mínimo), logo, zoom de impacto y destello en los cortes.
- **Variantes**: cambia el gancho y el orden de los clips para probar versiones distintas.
- **Copy del post** generado con hashtags, listo para copiar.
- **Exportación** a MP4 o WebM (según el navegador), con la música incluida.
- Los datos del formulario se guardan en el navegador (`localStorage`).

## Cómo usarla

Abrí `index.html` en Chrome o Edge (en computadora). Para que carguen las tipografías hace falta conexión a internet.

> El video se graba en tiempo real: mientras exporta, dejá la pestaña visible y no la minimices.

## Publicarla con GitHub Pages

1. Subí el repo a GitHub.
2. En el repo: **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Elegí la rama `main` y la carpeta `/ (root)`, y guardá.
4. En uno o dos minutos queda online en `https://<tu-usuario>.github.io/<nombre-del-repo>/`.

## Notas técnicas

- Todo está en un único archivo, `index.html` (HTML + CSS + JavaScript, sin dependencias ni build).
- El render usa `<canvas>` a 1080×1920. La exportación usa `canvas.captureStream()` + `MediaRecorder`, y la música se mezcla con Web Audio.
- Prioriza MP4 (H.264 + AAC) cuando el navegador lo soporta. Si no, exporta WebM.
- El botón **"Escribir guion con Claude"** y la descarga integrada usan capacidades que solo existen cuando la página se abre como artifact en claude.ai. Fuera de ahí, el botón de IA no aparece y la descarga usa un enlace común del navegador.

## Próximos pasos posibles

- Subtítulos automáticos de voz (Whisper).
- Voz en off generada a partir del guion.
- Guion con IA fuera de claude.ai (requiere un pequeño backend con la API de Anthropic).
- Detección automática del BPM de la canción.
- Publicación programada en Instagram, TikTok y YouTube Shorts.
