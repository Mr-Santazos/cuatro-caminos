# Cuatro Caminos

Colección de aventuras conversacionales en primera persona. En la portada eliges una historia y, al jugar, la mitad superior de la pantalla muestra una ilustración de lo que ves. Debajo se narra lo que sucede y tienes **cuatro botones** para decidir qué haces. La historia sigue según tus decisiones y la imagen cambia cuando cambia la vista.

## Historias

- **El Faro de Punta Gris**: naufragas en plena tormenta y tienes que encender un faro abandonado antes de que un barco encalle en el arrecife, y descubrir quién lo apagó. Tiene 130 escenas, 9 finales y un mapa para viajar entre los lugares que ya conoces.

## Características

- Ilustraciones vectoriales (SVG) dibujadas por código que reaccionan a lo que haces.
- Ambiente sonoro de tormenta y efectos de sonido sintetizados con Web Audio. No usa archivos de audio.
- Partidas guardadas: 3 ranuras más un guardado automático, en el navegador.
- Registro de los finales descubiertos en cada historia.
- Teclas 1–4 para elegir. Si tocas el texto mientras se escribe, aparece entero.

## Cómo jugar

Abre `index.html` en un navegador. No necesita instalación ni servidor.

Para publicarlo con GitHub Pages: ve a **Settings → Pages**, elige la rama `main` y la carpeta `/ (root)`.

## Añadir una historia

Cada historia es un objeto dentro de `STORIES` en `index.html`, con:

- sus escenas (`N`)
- sus ilustraciones (`SC`)
- sus objetos (`ITEMS`)
- los sonidos de cada escena (`SND`)
- el ambiente sonoro de cada lugar (`AMB`)
- el límite de decisiones (`MAXT`)

En cuanto la añades a la lista, aparece como un botón nuevo en la portada.

## Documentación para el desarrollo

- [`docs/CONTEXTO.md`](docs/CONTEXTO.md): cómo está organizado el código, el formato de las historias y escenas, los efectos de sonido, el mapa de El Faro, el historial de cambios y lo pendiente.
- [`docs/INSTRUCCIONES.md`](docs/INSTRUCCIONES.md): instrucciones de trabajo para Claude.
