# Contexto Cuatro Caminos

Contexto acumulado del desarrollo hasta el 8 de diciembre de 2026.

## Dónde está

- **Artifact en Claude:** «Cuatro Caminos», https://claude.ai/artifact/5qkZEqahV3Ak4U24yVPtjn. Su slug es `2733190b-f2ed-4f11-b4a3-e056e7f56a4d`.
- **GitHub:** `Mr-Santazos/cuatro-caminos`, rama `main`. Contiene `index.html` (el juego) y `README.md`.
- **GitHub Pages:** todavía no está activado. Se activa en Settings → Pages, con la rama `main` y la carpeta raíz.

## Qué es

Una colección de aventuras conversacionales en primera persona, del estilo de los librojuegos o «elige tu propia aventura».

- **Portada:** ilustración de un cruce nocturno con un poste de cuatro flechas y un farol. Debajo, el título «Cuatro Caminos», el lema «Historias ilustradas donde cada decisión abre un camino distinto» y una tarjeta-botón por historia. Cada tarjeta muestra el título, una frase de presentación y los finales descubiertos, y debajo un botón «Continuar partida · decisión N» si hay una partida automática. Al final se lee «Más historias en camino.».
- **Pantalla de juego:** 50 % de ilustración arriba, con el título de la historia y un medidor de tiempo. El otro 50 % es el panel inferior:
  - una fila con el inventario a la izquierda y los botones Sonido, Partidas e Inicio a la derecha
  - el texto narrado
  - una rejilla de 2×2 con los botones A, B, C y D
- **Estilo visual:** noche de tormenta en azul profundo (`#0b1320`), con texto claro y un acento ámbar de farol (`#ffc46b`). Las fuentes son *IM Fell English SC* para los títulos y *Spectral* para el texto.

## Funciones ya hechas

- **Escritura del texto:** se escribe letra a letra a 36 ms, con 320 ms de pausa en `. ! ? …` y 160 ms en `, ; :`. Al tocar el texto se completa. Los botones aparecen al terminar.
- **Ilustraciones:** cambian con un fundido cuando cambia la escena. Si la escena es la misma pero ha cambiado su estado, se redibujan sin fundido.
- **Ambiente sonoro:** lluvia, viento y mar, cada uno con su propio volumen según el lugar, más un filtro para los interiores. Hay truenos aleatorios cada 9–31 s, con destello en la imagen cuando estás fuera. En la cueva hay goteo.
- **Efectos de sonido:** unos 30, todos sintetizados.
- **Sonido sí/no:** el botón guarda la preferencia. El audio arranca con el primer toque, porque los navegadores lo exigen.
- **Partidas:** 3 ranuras manuales más una automática, que se guarda tras cada decisión real y no al cargar la página. No se puede guardar en un final.
- **Finales descubiertos:** se registran por historia.
- **Teclado:** las teclas 1–4 o A–D eligen opción y Escape cierra el diálogo de partidas.
- **Instalar como aplicación (PWA):** botón «Instalar el juego» en la portada, oculto si ya se juega instalado. Si el navegador ofrece la instalación (`beforeinstallprompt`, en Chrome, Edge y Android), abre su diálogo. Si no, muestra el diálogo `#idlg` con instrucciones para iOS, para cuando el juego está dentro de un marco (como el artifact, donde no se puede instalar) o para usar el menú del navegador.
- **Icono:** el poste con cuatro carteles y el farol encendido sobre fondo azul noche. Es un SVG en el `<link id="favicon">` del `<head>`, que también sirve de icono de pestaña. Al cargar, un script lo dibuja en un canvas para sacar los PNG de 192, 512 y 512 «maskable», y el de 180 para `apple-touch-icon`. El manifiesto se genera como `data:` URL con `start_url` y `scope` absolutos de la página actual. No hay service worker, así que no funciona sin conexión.

## Cómo está organizado `index.html`

Es un único archivo de unas 500 líneas. Todo el script está dentro de un bloque `{ … }`.

1. `<head>`: fuentes, variables de color y `prefers-reduced-motion`.
2. Portada: `#home`, una sección fija con su SVG y `#list`.
3. Juego: `.view` con `#flash`, el HUD (`#ttl`, `#mlab` y `#mt`, que es el medidor) y `.panel` (`#inv`, botones `#snd`/`#sv`/`#hm`, `#txt`, `#opts`).
4. El diálogo `#dlg` de partidas y el aviso flotante `#toast`.
5. Script, por partes:
   - **Estado:** `S={f:{}, t:0, scene, node}`, donde `f` son los flags y objetos y `t` las decisiones. Variables de la historia activa: `let N,SC,ITEMS,SND,AMB,OUT,PL,MAXT,STORY`. Ayudas `has(k)` y `set(...k)`.
   - **Ayudas de dibujo:** `sky(a,b,id)` crea el cielo con degradado y define `#glow`. `clouds(color,y,…)` y `fog(y,…)` dibujan nubes y niebla de borde difuso que se desplazan. `waves(y,color,opacidad,clase,amplitud)` y `foam(y,…)` hacen olas y espuma animadas (clases `wv1`/`wv2`). `rain(opacidad)` dibuja dos capas de lluvia. También están `ship(x,y,escala,inclinación)` (el *Tomás II*, un pesquero de vapor con humo), `tower(x,base,altura,encendido)` (el faro con sillares, balcón, linterna y cúpula) y `pine(x,base,altura,color,balanceo)`. `finish(viñeta,grano)` añade la viñeta y un grano de papel que se genera una vez en un canvas (`makeGrain`). `shipPos()` devuelve un valor de 0 a 1 según `S.t/MAXT`. `SC_OLD` guarda las versiones anteriores de `lampara`, `marta` y `cueva`, que `SC_FARO` reutiliza con capas añadidas.
   - **Zona segura de las ilustraciones:** el SVG se recorta con `slice`; en móvil vertical solo se ve x≈75–325 y en escritorio ancho y≈45–215. Lo importante de cada escena va ahí dentro.
   - **Datos de El Faro:** `SC_FARO`, `N_FARO`, `ITEMS_FARO`, `MAXT_FARO=26`, `AMB_FARO`, `OUT_FARO`, `PL_FARO` y `SND_FARO`.
   - **Audio:** objeto `A`. `initAudio()` crea las capas lluvia, viento y mar con `layer(...)`. Además están `setAmb(escena)`, `thunderLoop()` y `dripLoop()`, y las primitivas `nz()` (ruido filtrado con envolvente), `tone()` y `thud()`. El objeto `FX` guarda los efectos; cada uno devuelve su duración para poder encadenarlos. `sfx('efecto1 efecto2')` los reproduce en secuencia.
   - **Motor:** `draw(escena)`, `inv()`, `type(html, alTerminar)` y `go(id, contar=true, cargar=false)`.
   - **Partidas:** `readSaves()`, `save(ranura)`, `slotsUI()` y `toast()`.
   - **Historias:** `STORIES[]`, `useStory(s)`, `homeUI()` y `showHome()`.

### Esquema de una historia (entrada de `STORIES`)

```js
{id:'faro', key:'faro', title:'El Faro de Punta Gris',
 blurb:'Naufragas en plena tormenta…', meter:'Barco', start:'inicio',
 N, SC, ITEMS, SND, AMB, OUT, PL, MAXT}
```

- `key`: prefijo de localStorage (`key-partidas`, `key-finales`).
- `meter`: etiqueta del medidor de tiempo.
- `MAXT`: número de decisiones. Al llegar a él se fuerza un final (en El Faro, `naufragio`, salvo que la lámpara ya esté encendida). Para otra historia, ese «final forzado» hay que generalizarlo, por ejemplo con `STORY.timeout`.
- `ITEMS`: `{flag: 'Nombre visible'}`. Solo los flags que aparecen aquí se muestran en el inventario.
- `AMB`: `{escena: [lluvia, viento, mar, corteFiltroHz]}`. Valores de 0 a 1,3; filtro de 14000 en exteriores y de 450 a 700 en interiores.
- `OUT`: escenas exteriores, donde el trueno provoca un destello.
- `PL`: `{escena: 'Nombre del lugar'}`, que se muestra en las ranuras de guardado.
- `SND`: `{nodo: 'efecto1 efecto2'}` o `{nodo: anterior => '…'}` para que el sonido dependa de la escena de la que vienes.

### Esquema de una escena (nodo de `N`)

```js
nodo:{img:'cueva',                      // clave de SC que se dibuja
  on:()=>set('lente'),                  // efecto al entrar (no se ejecuta al cargar partida)
  t:`<p>Texto…</p>` | ()=>`…`,          // HTML; <b> para lo importante, <q> para diálogos
  o:[['Etiqueta','destino'], ['Etiqueta', ()=>has('x')?'a':'b'], …]  // exactamente 4; también puede ser ()=>[…]
}
fin:{go:()=>has('cambiada')?'final_bueno':'final_medio'}   // nodo que solo redirige
final_x:{img:'amanecer', end:'Final: Nombre', t:'…'}        // final
```

### Efectos de sonido disponibles (`FX`)

thunder, drip, creak, door, lock, rattle, snap, clank, clank2, match, fire, ignite, pickup, key, page, drawer, knock, splash, wade, fall, steps, pour, glass, gust, wave, horn, crash, drown, whir, chime, dark.

## Historia 1: El Faro de Punta Gris

**Premisa:** despiertas en una playa tras un naufragio, en plena tormenta. Un faro está apagado y un barco, el *Tomás II*, va directo al arrecife. Tienes 26 decisiones.

**Ilustraciones (`SC_FARO`):**

- playa: con el barco acercándose según `shipPos`
- faro: candado o puerta abierta, y torre encendida
- cabana: cabaña por fuera
- cabint: interior de la cabaña; las cerillas y la llave desaparecen al cogerlas y la chimenea se ve encendida
- bosque: Marta con el farol, que desaparece cuando te acompaña
- marta: primer plano de ella
- cueva: oscura o iluminada por la cerilla, con tu mano visible; la lente aparece o no y la marea se ve más alta
- faroint: planta baja; el aceite desaparece al cogerlo y la palanca cambia de posición
- escalera
- lampara: con sus estados (ver abajo)
- amanecer, naufragio y ahogado

**Estados de la lámpara:**

- depósito: lleno de aceite ámbar (`llena`) o seco
- lente: rajada y sucia, o nueva y limpia (`cambiada`)
- llama: apagada, con la mecha fría, o encendida (`encendido`)
- giro: quieta con un haz fijo, o girando (`girando`), con los paneles desplazándose y una franja de luz que barre la sala

**Personaje:** Marta, la viuda del farero Tomás. Su hijo patronea el barco. Puede acompañarte (flag `anciana`); entonces golpea la palanca desde abajo y te permite ir del bosque al faro directamente.

**Flags importantes:**

- cuchillo y aceite: en el bote
- aceite: también en la planta baja del faro
- cerillas, llave y leido (el diario): en la cabaña
- lente: en la cueva, con luz o con Marta
- abierto: la puerta del faro
- herido: aparece al trepar o al avanzar a oscuras; en la escalera, si saltas el peldaño roto, te caes
- luzcueva: se borra al salir al bosque
- llena, cambiada, encendido y girando: los estados de la lámpara
- marea, fuego, palanca y quemado: estados secundarios

**El diario dice:** la lámpara necesita aceite, la lente de repuesto está en la cueva, si el mecanismo se atasca hay que dar dos golpes a la palanca y no hay que entrar en la cueva con la marea subiendo.

**Los 4 finales:**

1. **El faro vive** (`final_bueno`): con la lente cambiada, la lámpara encendida y dos golpes a la palanca, por ti o por Marta. Pasa por la escena `gira`.
2. **Luz rota** (`final_medio`): lo mismo, pero con la lente rajada.
3. **El arrecife** (`naufragio`): se acaba el tiempo, esperas a que la lente gire sola o golpeas mal la palanca.
4. **La marea** (`ahogado`): te quedas o insistes dentro de la cueva cuando sube el agua.

**Ruta óptima al final bueno**, de unas 20 decisiones: cabaña → entrar → cerillas → mirar por la ventana → bosque → acercarse a Marta → pedirle que te acompañe → cueva → encender una cerilla → coger la lente → faro, con la llave o forzando con el cuchillo → coger el aceite → subir pegado a la pared → llenar, cambiar la lente y encender → gritarle a Marta.

## Historial de cambios

1. **Versión inicial:** pantalla partida, ilustraciones SVG por escena, 4 botones, inventario, medidor del barco y 4 finales.
2. **Sonido:** tormenta y unos 30 efectos sintetizados. También partidas guardadas (3 ranuras más la automática) y escritura más lenta, con pausas en la puntuación.
3. **Escenas que reaccionan:** la cueva se ilumina con la cerilla, hay un primer plano de Marta al hablar con ella y la lámpara muestra todos sus estados. Se añadieron la escena `gira` (la lente empieza a girar, con un sonido de engranajes) y las opciones «Revisar el depósito» y «Limpiar la lente nueva».
4. **Cuatro Caminos:** portada con selector de historias, botón Inicio y motor preparado para varias historias.
5. **GitHub:** se subió todo al repositorio `Mr-Santazos/cuatro-caminos`.
6. **Instalación:** icono de pestaña y de aplicación con el poste de los cuatro caminos, manifiesto y botón «Instalar el juego».
7. **El Faro, primera entrega de la ampliación:** ilustraciones más detalladas (nubes y niebla en movimiento, olas con espuma, pinos que se balancean, faro y barco con más detalle, grano y viñeta, arrecife visible, Marta en la planta baja cuando te acompaña) y textos más narrativos en las 60 escenas, con las mismas opciones, flags e identificadores. En móvil, el inventario pasa a su propia fila.

## Pendiente o ideas

- Valorar subir el límite de El Faro de 26 a unas 32 decisiones. El usuario no conseguía el final bueno y se le explicó la ruta. Está ofrecido, pero aún no se ha decidido.
- Escribir la segunda historia; el tema está sin elegir.
- Generalizar el final por tiempo agotado para cada historia (`STORY.timeout`) y el sonido de ambiente de cada historia (ahora todas usan lluvia, viento y mar).
- Activar GitHub Pages. Hace falta para poder instalar el juego, porque dentro del artifact no se puede.
- Ampliar El Faro (plan aprobado): de 60 a unas 130 escenas en tres actos (naufragio, misterio de los raqueros y la muerte de Tomás, encender el faro), lugares nuevos (aldea con embarcadero, capilla y cementerio, sala de guardia, galería exterior), más conversación con Marta, un antagonista, unos 7 finales y unas 45 decisiones. Ilustraciones más detalladas (texturas y niebla con filtros SVG, cielo en capas, olas y árboles animados, personajes con expresiones, primeros planos de objetos). Se hará en dos entregas: la primera (ilustraciones y texto de las escenas actuales) ya está hecha; falta la trama nueva y redibujar del todo `lampara`, `marta` y `cueva`. Ya hay pistas sembradas: el candado del faro es más nuevo que la puerta y en un barril alguien contaba días.
- Las historias futuras pueden variar en estilo visual y género, relacionadas o no; lo único común es la mecánica de las 4 opciones. El motor no debe asumir nada de una historia concreta.
- Valorar un service worker (archivo aparte) para jugar sin conexión.
