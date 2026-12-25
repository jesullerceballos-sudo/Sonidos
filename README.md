# Sonidos · Faro Sonoro

App personal (un solo archivo, `index.html`) para buscar, escuchar y guardar en tu teléfono sonidos de [Freesound](https://freesound.org/) para usar en tu juego. No está pensada para compartir con mucha gente ni para escritorio.

## Cómo usarla

1. Abre la página publicada (GitHub Pages) o el archivo `index.html` en tu navegador, con conexión a internet.
2. La primera vez te pedirá tu clave gratis de Freesound:
   entra a <https://freesound.org/apiv2/apply>, crea la aplicación y copia el valor de **«Client secret/Api key»** (no el «Client id»).
3. Pégala en **Ajustes → Guardar y probar**. Se guarda solo en tu navegador, nunca en este repositorio.
4. Busca en español o inglés, escucha la preview, toca la onda del detalle para saltar a una posición, activa **Repetir** para oírla en bucle, y agrega lo que te sirva con **+**.
5. En tu carrito puedes **descargar el MP3** de cada sonido desde su detalle y **descargar los créditos (.txt)** con autor y licencia de todo lo guardado.

## Licencias

Cada sonido en Freesound tiene su propia licencia (CC0, CC BY, CC BY-NC…). La app muestra avisos de crédito obligatorio y de uso no comercial en el carrito. La API gratuita de Freesound es para uso no comercial: si tu juego va a generar dinero, consulta las condiciones en freesound.org.

## Notas personales

* Hecho para usar en el teléfono, en una sola columna.
* La clave, el carrito y el historial se guardan por dirección web en `localStorage`: si cambias de dirección (otro repo, otro dominio), vuelven a empezar.
* Para “instalarla” en Android: abre la dirección publicada en Chrome y elige **Añadir a pantalla de inicio**.
