# GALLEYFIX · web

Web de presentación y política de privacidad de GALLEYFIX (RDRP Studio).

- `index.html` (español) y `en.html`, `de.html`, `fr.html`, `it.html`, `pt.html`.
- `galleyfix-privacidad-xx.html`: política de privacidad en cada idioma.
- `privacy.html`: la dirección que abre la app; lleva a la política en el idioma del usuario.
- `img/`: icono, imagen principal por idioma (`hero-xx.webp`), imagen para redes (`og.jpg`) y capturas por idioma (`img/<idioma>/NN.webp`).
  Si falta una captura en un idioma, se usa la española.

Las páginas se generan con los scripts de `GALLEYFIX/web/tools` (`texts.py`, `privacy.py`, `build.py`, `frame.py`, `hero.py`).

Publicación: sube estos archivos a la raíz del repositorio `rdrp-studio/galleyfix-web` y activa Pages
en Settings → Pages (rama `main`, carpeta `/ (root)`). Quedará en https://www.rdrp-studio.com/galleyfix-web/
