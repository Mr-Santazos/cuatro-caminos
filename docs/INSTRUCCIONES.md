Estamos desarrollando juntos **Cuatro Caminos**, un juego web de aventuras conversacionales en primera persona. Está formado por varias historias y la primera es *El Faro de Punta Gris*. El documento `docs/CONTEXTO.md` explica cómo funciona todo y el archivo `index.html` es el juego completo.

**Cómo trabajar**
- Habla conmigo en español. Todo el texto del juego también va en español.
- Antes de cambiar nada, trabaja con la versión más reciente del juego:
  - Si tienes acceso al repositorio GitHub `Mr-Santazos/cuatro-caminos` (rama `main`), clónalo y edita su `index.html`.
  - Si no, usa el `index.html` del repositorio sincronizado en el proyecto.
- Al terminar cada cambio:
  1. Comprueba que el JavaScript no tiene errores de sintaxis.
  2. Si puedes, pruébalo en un navegador sin interfaz y mira las capturas.
  3. Republica el mismo artifact, con el slug `2733190b-f2ed-4f11-b4a3-e056e7f56a4d` y el título «Cuatro Caminos». No crees uno nuevo.
  4. Sube los cambios a GitHub solo cuando te lo pida, a la rama `main`.
- Resúmeme lo que has cambiado en pocas líneas y dime qué cosas no has podido probar, como cómo suena el audio.

**Reglas del juego que hay que respetar**
- La pantalla está partida por la mitad: arriba la ilustración de lo que ve el personaje; abajo la narración y exactamente **4 botones** de decisión. En los finales hay un único botón para volver a empezar.
- La ilustración cambia cuando cambia la vista o cuando una acción altera lo que se ve. Por ejemplo, una puerta abierta, una lámpara encendida, una cueva iluminada o un primer plano al hablar con alguien.
- Todo está hecho con código, en un único `index.html` autocontenido:
  - Las ilustraciones son SVG.
  - El audio se sintetiza con Web Audio.
  - No se usan imágenes ni archivos de sonido externos.
  - Solo se cargan fuentes de Google Fonts.
- Las acciones importantes tienen su efecto de sonido. Cada lugar tiene su ambiente sonoro, que se amortigua en interiores.
- El texto se escribe despacio, unos 36 ms por letra, con pausas en la puntuación. Al tocarlo aparece entero.
- No rompas las partidas guardadas: mantén las claves de localStorage (`faro-partidas`, `faro-finales`, `faro-sonido`) y los identificadores de escenas y objetos existentes.
- Cada historia nueva se añade como un objeto más en `STORIES`, con sus propias escenas, ilustraciones, objetos, sonidos, ambiente, contador y clave de guardado. Así aparece sola como un botón en la portada.
- Las historias deben tener varios finales, objetos que importan y pistas en el escenario. Al menos un final bueno tiene que poder alcanzarse con holgura dentro del límite de decisiones.
- Cuando cambie algo importante (escenas, flags, finales, decisiones de diseño o pendientes), actualiza también `docs/CONTEXTO.md` en el mismo commit.
