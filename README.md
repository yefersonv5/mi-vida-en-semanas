# Mi vida en semanas

Última actualización: 30 de noviembre de 2026

Página: https://yefersonv5.github.io/mi-vida-en-semanas/

## Contexto

Herramienta propia para generar fondos de pantalla de bloqueo con la vida en semanas (inspirada en thelifecalendar.com). Es un solo archivo `index.html` autónomo: funciona sin internet, sin librerías externas y guarda la configuración en el navegador.

## Hallazgos

- El visor de archivos de la app de Claude no permite usar bien el selector de fecha ni descargar; por eso se publicó en GitHub Pages.
- En Safari de iPhone los campos de fecha y las listas desplegables se salían de su recuadro; se corrigió forzando altura, ancho y estilo propios en los campos.

## Decisiones

- Publicación en GitHub Pages desde la rama `main`, carpeta raíz.
- Modos disponibles: vida en semanas (52 semanas por año, contadas desde cada cumpleaños) y año en días.
- El fondo no se actualiza solo: se vuelve a generar y guardar cada semana.
- `mi-vida-en-semanas.html` es copia idéntica de `index.html`; la página publicada usa `index.html`.

## Pendientes

- Elegir nuevos modos para agregar (vida por etapas, cuenta regresiva a una meta, año por meses, "cuántos quedan").
