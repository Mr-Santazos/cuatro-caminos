# Contexto Cuatro Caminos

Contexto acumulado del desarrollo hasta el 14 de diciembre de 2026.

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
- **Estilo visual:** cada historia trae el suyo en `STORY.theme`. La portada y El Faro usan noche de tormenta en azul profundo (`#0b1320`), con texto claro y un acento ámbar de farol (`#ffc46b`), y las fuentes *IM Fell English SC* para los títulos y *Spectral* para el texto. Valdeluz usa negro verdoso de hospital, acento de cera (`#d8c78f`), *Special Elite* (máquina de escribir) para los títulos y *Crimson Pro* para el texto. Medianoche en la Gran Vía va en blanco y negro con un único color, el rojo de neón (`#ff4d6a`), *Limelight* (art déco) para los títulos y *Libre Baskerville* para el texto. Bajo el hielo de Europa usa azul casi negro (`#05080f`), acento cian de pantalla (`#5fe3ff`) con ámbar y rojo para las alarmas, *Orbitron* para los títulos y *Exo 2* para el texto; las frases de la IA Asterión van con `<q class="ia">` (Orbitron, en cian). ¡Que vivan los novios! usa noche de verano en morado (`#1a1030`), acento dorado de guirnalda (`#ffd98a`) con rosa, *Pacifico* para los títulos y *Nunito* para el texto. La paga de Tabernas usa marrón tostado (`#1c0f08`), acento naranja de atardecer (`#ff9a3a`), *Rye* (tipografía de cartel del Oeste) para los títulos y *Lora* para el texto; el cielo de cada ilustración se enrojece y el sol baja a medida que pasan las decisiones. La estrella de Valdecielo usa negro verdoso de montaña (`#070b0a`), acento violeta de la estrella (`#b48cff`), *Cinzel* (capitales romanas) para los títulos y *EB Garamond* para el texto; la estrella crece y abre un ojo a medida que baja la cordura. En la portada, el título de cada tarjeta sale con la fuente de su historia.

## Funciones ya hechas

- **Escritura del texto:** se escribe letra a letra a 36 ms, con 320 ms de pausa en `. ! ? …` y 160 ms en `, ; :`. Al tocar el texto se completa. Los botones aparecen al terminar.
- **Ilustraciones:** cambian con un fundido cuando cambia la escena. Si la escena es la misma pero ha cambiado su estado, se redibujan sin fundido.
- **Ambiente sonoro:** cada historia define sus capas y sus sonidos periódicos en `STORY.sound` (ver el esquema). El Faro: lluvia, viento y mar, truenos cada 9–31 s con destello fuera y goteo en la cueva. Valdeluz: viento que silba en la nieve, rumor grave, zumbido del generador y un coro lejano que sube a partir de las tres; tictac del reloj en el vestíbulo, toses en el pabellón y apagones breves de la luz (destello negro) en interiores. La portada tiene su propio ambiente nocturno (brisa muy ligera, grillos, algún ladrido y algún aullido lejanos) y, al volver a ella, todo el sonido de la historia se corta.
- **Efectos de sonido:** unos 30, todos sintetizados.
- **Sonido sí/no:** el botón guarda la preferencia. El audio arranca con el primer toque, porque los navegadores lo exigen.
- **Partidas:** 3 ranuras manuales más una automática, que se guarda tras cada decisión real y no al cargar la página. No se puede guardar en un final.
- **Finales descubiertos:** se registran por historia.
- **Teclado:** las teclas 1–4 o A–D eligen opción y Escape cierra los diálogos de partidas y mapa.
- **Opciones gratuitas:** una opción con un tercer elemento verdadero (`['Volver','plaza',1]`) no gasta decisión: el clic llama a `go(destino, !op[2])`. Solo la usa La estrella de Valdecielo, para mirar el inventario, pasar páginas, elegir objetos, las pistas y Volver. Las demás historias usan opciones de dos elementos y no cambian.
- **Detalles animados (`STORY.det`):** cada historia puede traer `det={escena:()=>svg}`. `draw()` mete ese SVG encima de la escena, justo antes de la viñeta y el grano de `finish()`. Así se añade atrezo y animaciones sin tocar las funciones de `SC`. Ayudas globales (junto a `glow`): `xBolt` (relámpago intermitente con destello), `xBirds` (pájaros que cruzan aleteando), `xRip` (ondas en charcos o agua), `xSparks` (chispas que suben), `xMotes` (polvo en la luz), `xDrips` (gotas que caen), `xBlink` (párpados que parpadean, color de piel y ojos `[x,y,rx,ry]`), `xMoth` (polillas alrededor de una luz), `xGlint` (destellos), `xSplash` (salpicaduras), `xBob` (balanceo de algo que flota), `xWinFl` (ventana que parpadea), `xPuff` (vaho o humo que sube), `xEyes` (ojos que brillan en la oscuridad), `xFish` (peces), `xLeaves` (hojas que caen) y `xD(i)` (retraso de animación). Clases CSS: `xbolt`, `xbird`, `xflap`, `xrip`, `xspark`, `xblink`, `xglint`, `xsplash`, `xbob`, `xpuff`, `xleaf`, `xpulse`. Con `prefers-reduced-motion` se paran todas.
- **Mapa:** botón «Mapa» en la barra de herramientas, visible si la historia trae `map`. Muestra una carta de la isla con los lugares visitados (flags `v_<lugar>`, que se marcan en `go()` con `markVisited()`) y botones para viajar a ellos. Viajar cuesta una decisión, como cualquier otra (cuenta para el medidor). Solo se puede usar en las escenas de `map.free` y no cuando `map.block()` es verdadero; `map.why()` explica el motivo y `map.travel(lugar)` se ejecuta antes de viajar.
- **Instalar como aplicación (PWA):** botón «Instalar el juego» en la portada, oculto si ya se juega instalado. Si el navegador ofrece la instalación (`beforeinstallprompt`, en Chrome, Edge y Android), abre su diálogo. Si no, muestra el diálogo `#idlg` con instrucciones para iOS, para cuando el juego está dentro de un marco (como el artifact, donde no se puede instalar) o para usar el menú del navegador.
- **Icono:** el poste con cuatro carteles y el farol encendido sobre fondo azul noche. Es un SVG en el `<link id="favicon">` del `<head>`, que también sirve de icono de pestaña. Al cargar, un script lo dibuja en un canvas para sacar los PNG de 192, 512 y 512 «maskable», y el de 180 para `apple-touch-icon`. El manifiesto se genera como `data:` URL con `start_url` y `scope` absolutos de la página actual. No hay service worker, así que no funciona sin conexión.

## Cómo está organizado `index.html`

Es un único archivo de unas 4100 líneas. Todo el script está dentro de un bloque `{ … }`.

Hay dos scripts: `#cc-main` (el juego) y `#cc-app` (instalación y aviso de versión nueva). Su texto y `<meta name="cc-version">` forman la firma con la que la app detecta que hay versión nueva: si un cambio toca solo HTML o CSS, sube `cc-version`.

1. `<head>`: fuentes, variables de color y `prefers-reduced-motion`.
2. Pantalla de entrada `#splash` (título e «Iniciar») y portada: `#home`, una sección fija con su SVG, el altavoz `#hsnd`, el aviso `#hupd` y `#list`.
3. Juego: `.view` con `#flash`, el HUD (`#ttl`, `#mlab` y `#mt`, que es el medidor) y `.panel` (`#inv`, botones `#snd`/`#sv`/`#hm`, `#txt`, `#opts`).
4. El diálogo `#dlg` de partidas y el aviso flotante `#toast`.
5. Script, por partes:
   - **Estado:** `S={f:{}, t:0, scene, node}`, donde `f` son los flags y objetos y `t` las decisiones. Variables de la historia activa: `let N,SC,ITEMS,SND,AMB,OUT,PL,MAXT,STORY`. Ayudas `has(k)` y `set(...k)`.
   - **Ayudas de dibujo:** `sky(a,b,id)` crea el cielo con degradado y define `#glow`. `clouds(color,y,…)` y `fog(y,…)` dibujan nubes y niebla de borde difuso que se desplazan. `waves(y,color,opacidad,clase,amplitud)` y `foam(y,…)` hacen olas y espuma animadas (clases `wv1`/`wv2`). `rain(opacidad)` dibuja dos capas de lluvia. También están `ship(x,y,escala,inclinación)` (el *Tomás II*, un pesquero de vapor con humo), `tower(x,base,altura,encendido)` (el faro con sillares, balcón, linterna y cúpula) y `pine(x,base,altura,color,balanceo)`. `finish(viñeta,grano)` añade la viñeta y un grano de papel que se genera una vez en un canvas (`makeGrain`). `shipPos()` devuelve un valor de 0 a 1 según `S.t/MAXT`. 
   - **Zona segura de las ilustraciones:** el SVG se recorta con `slice`; en móvil vertical solo se ve x≈75–325 y en escritorio ancho y≈45–215. Lo importante de cada escena va ahí dentro.
   - **Datos de El Faro:** `SC_FARO`, `N_FARO`, `ITEMS_FARO`, `MAXT_FARO=40`, `AMB_FARO`, `OUT_FARO`, `PL_FARO`, `MAP_FARO`, `SND_FARO` y `SOUND_FARO`.
   - **Detalles de El Faro:** `DET_FARO` (animaciones por escena) y `FX2_FARO` (atrezo estático que se suma a `DET_FARO`), justo antes de `STORIES`.
   - **Detalles de Valdeluz:** `DET_VAL` (con `vCrow` cuervo y `vBulb` bombilla que parpadea), asignado con `STORY_VAL.det=DET_VAL`, justo antes de `STORIES`.
   - **Detalles de la Gran Vía:** `DET_NOIR` (con `nLid` párpados con la media cara en sombra, `nDark`, `nSmoke` humo de cigarro, `nNeon` halo de neón que titila y `nReel` bobinas que giran), asignado con `STORY_NOIR.det`.
   - **Detalles de Europa:** `DET_EUR` (con `eLed` pilotos que parpadean, `eBub` burbujas, `eAlarm2` alarma que late y `eStar` estrella fugaz), asignado con `STORY_EUR.det`.
   - **Detalles de la boda:** `DET_BODA` (con `bdTw` bombillas de la guirnalda que titilan, `bdFly` luciérnagas, `bdConf` confeti, `bdNote` notas de música que suben y `bdLid` párpados), asignado con `STORY_BODA.det`.
   - **Detalles de Tabernas:** `DET_WEST` (con `wsTumble` matojo rodante, `wsVult` buitres en círculo, `wsHeat` calima, `wsDust` polvo, `wsTail` cola de caballo y `wsLid` párpados), asignado con `STORY_WEST.det`.
   - **Detalles de Valdecielo:** `DET_LOV` (con `lvGlyph` estrellas de nueve puntas que suben, `lvLant` faroles de la Hermandad que cruzan, `lvLid` párpados y `lvFog` niebla), asignado con `STORY_LOV.det`.
   - **Datos de Valdeluz** (justo antes de `STORIES`): ayudas de dibujo propias (`snowfall`, `vmoon`, `vmounts`, `vpine`, `sanat` para el edificio, `nun` para Sor Inés, `soul` para las ánimas, `vroom`/`vP`/`vwains`/`vtiles` para habitaciones en perspectiva, `vbed`, `vbulb`, `vport` para retratos), `SC_VAL`, `N_VAL`, `ITEMS_VAL`, `MAXT_VAL=36`, `AMB_VAL`, `OUT_VAL`, `PL_VAL`, `SND_VAL`, `SOUND_VAL`, `MAP_VAL`, los efectos nuevos (añadidos a `FX` con `Object.assign`) y `STORY_VAL`.
   - **Datos de Medianoche en la Gran Vía** (marcados con el comentario `/* @@noir@@ */`): ayudas de dibujo propias (`neon` para rótulos con halo, `nrefl` reflejos en el suelo mojado, `blinds`/`blindLight` sombras y luces de persiana, `nman` y `nwoman` siluetas con sombrero, `ncar` coche de los cuarenta, `nfacade` fachadas en perspectiva, `nface` retrato con media cara en sombra, parametrizado para cada personaje), `SC_NOIR`, `ITEMS_NOIR`, `N_NOIR` (con los menús `nDesp`, `nCalle`, `nTaxi`, `nTel`, `nSol`, `nCor`, `nAlm`, `nLolaConf`, `nLolaDuda` y `n4`, que muestra primero las preguntas no hechas), `AMB_NOIR`, `OUT_NOIR`, `PL_NOIR`, `SND_NOIR`, efectos nuevos, el jazz (`JAZZ`, `jtone`, `jazzBar`), `SOUND_NOIR`, `MAP_NOIR` y `STORY_NOIR`.
   - **Datos de Bajo el hielo de Europa** (marcados con `/* @@europa@@ */`): ayudas de dibujo con prefijo `e` (`eSky`, `eJup` Júpiter con bandas y mancha roja, `eIce`, `eMod`, `eTower`, `eSuit` astronauta, `eHud` esquinas de casco con el O₂, `eAlarm` luz de emergencia, `eEye` ojo de Asterión, `ePanels`, `eGlowDots`, `eFace` retrato de tripulante), `eO2()` (porcentaje de oxígeno según el medidor), `SC_EUR`, `ITEMS_EUR`, `N_EUR` (con los menús `eA` anillo superior, `eB` anillo inferior, `eFuera`, `eIr` conversación con Iriarte, `eDes` tras desarmarla, `eIrRadio` y `e4`), `AMB_EUR`, `OUT_EUR`, `PL_EUR`, `SND_EUR`, efectos nuevos, `SOUND_EUR`, `MAP_EUR` y `STORY_EUR`.
   - **Datos de ¡Que vivan los novios!** (marcados con `/* @@boda@@ */`): ayudas de dibujo con prefijo `bd` (`bdSky`, `bdLights` guirnalda de bombillas, `bdTable`, `bdGuest` invitado, `bdCam` camelio, `bdPazo`, `bdHorreo`, `bdFonte`, `bdPavo`, `bdClock` reloj de la cuenta atrás en cada lugar, `bdConfeti`, `bdFuegos`, `bdEmpanadas`, `bdFace` retrato de dibujos, `bdObj` primeros planos), `bdHora()`, `SC_BODA`, `ITEMS_BODA`, `N_BODA` (menús `bdA` carpa, `bdJ` jardín, `bdS` sendero, `bdP` pazo y `bd4`), `AMB_BODA`, `OUT_BODA`, `PL_BODA`, `SND_BODA`, efectos nuevos, la gaita (`GAITA`, `gtone`, `gaitaBar`), `SOUND_BODA`, `MAP_BODA` y `STORY_BODA`.
   - **Datos de La paga de Tabernas** (marcados con `/* @@tabernas@@ */`): ayudas de dibujo con prefijo `ws` (`wsK` avance de la tarde, `wsMix` mezcla de colores, `wsSky` y `wsSun` cielo y sol que bajan, `wsMesas` cerros de Tabernas, `wsGround`, `wsFront` fachadas falsas, `wsChumbera`, `wsMan`, `wsHorse`, `wsCoffin`, `wsTruck`, `wsFilm` grano de película, `wsFace` retratos, `wsObj` primeros planos), `wsHora()`, `SC_WEST`, `ITEMS_WEST`, `N_WEST` (menús `wsP` poblado, `wsF` afueras, `wsC` cuadras y `ws4`), `AMB_WEST`, `OUT_WEST`, `PL_WEST`, `SND_WEST`, efectos nuevos, la música (`OESTE`, `wtone`, `oesteBar`), `SOUND_WEST`, `MAP_WEST` y `STORY_WEST`.
   - **Datos de La estrella de Valdecielo** (marcados con `/* @@valdecielo@@ */`): ayudas de dibujo con prefijo `lv` (`lvK` pérdida de cordura de 0 a 1, `lvMiedo(n)` suma n al medidor y la mitad con el medallón, `lvStar` la estrella que se vuelve ojo, `lvSky`, `lvMontes`, `lvNiebla`, `lvCasa`, `lvGeo`, `lvFin`, `lvFace` retratos, `lvObj` primeros planos de los 30 objetos, `LVIMG` alias), `SC_LOV`, `ITEMS_LOV`, `LV_DESC` (descripción de cada objeto), `LV_COMB` (combinaciones `'a+b'` en orden alfabético: `{rm, add, t, miedo}`, o solo `{t}` para pistas de combinaciones fallidas), `LV_USE` (`{lugar:{objeto:'nodo'}}`), `lvUse`, `lvCombine`, `lvPage` (listas de objetos paginadas en 4 botones), `lv4` (preguntas no hechas primero), `N_LOV` (con nodos generados `it_<obj>`, `us_<obj>`, `c1_<obj>` y `c2_<obj>` para cada objeto), `AMB_LOV` (`lvA`, el zumbido sube al perder cordura), `OUT_LOV`, `PL_LOV`, `SND_LOV`, efectos nuevos, `SOUND_LOV`, `MAP_LOV` y `STORY_LOV`.
   - **Tema:** `theme(t)` pone las variables CSS de la historia (`--bg`, `--panel`, `--ink`, `--mute`, `--amb`, `--line`, `--btn`, `--btnh`, `--btnb`, `--title`, `--tf` fuente de títulos, `--bf` fuente de texto, `--fl` color del destello) y las quita al volver a la portada.
   - **Audio:** objeto `A`. `initAudio()` crea el contexto, el filtro de interiores `A.muff` y la salida de efectos. `storyLayers(historia)` crea las capas de cada historia la primera vez que suena (con `layer(...)` para ruido filtrado u `oscLayer(...)` para osciladores) y arranca sus bucles con `loopFx()`. `setAmb(escena)` sube las capas de la historia activa y silencia las demás; con `'home'` silencia el bus de las historias y sube la noche de la portada. Buses: `A.out` es la salida final (el botón Sonido actúa sobre él); `A.master` es el bus de las historias (capas, `A.muff`, `A.fx` y la música de cada historia cuelgan de él) y se pone a 0 en la portada, así que también callan las notas y efectos ya programados; `A.night` es el bus de la portada, creado por `nightAmb(on)`: brisa muy ligera con rachas suaves (`A.nBz`, ruido entre 350 y 1400 Hz, mucho más baja que el viento de las historias), un trino continuo y lejano de grillos de árbol (`A.nTr`), un par de grillos lejanos, cada uno con su tono, ritmo y posición estéreo (`nightCrickets`, cada chirrido con `chirp`: 3 a 5 golpes de 16 ms con la nota cayendo y un armónico débil; pasan por `A.nDist`), ladridos lejanos cada 10–28 s (`nightBark`/`bark`: tandas irregulares; diente de sierra con temblor por tres formantes, golpe de aire y a veces otro perro que contesta) y aullidos cada 24–55 s, a veces a dos voces (`nightHowl`), con filtro y eco de distancia (`A.nFar`, `A.nEcho`). La noche arranca con el primer toque en cualquier sitio de la página (`pointerup`, `touchend`, `click` o `keydown`, que son los que el navegador acepta como gesto también en móvil). `flash(color)` hace el destello de la imagen. Las primitivas son `nz()` (ruido filtrado con envolvente), `tone()` y `thud()`. El objeto `FX` guarda los efectos; cada uno devuelve su duración para poder encadenarlos. `sfx('efecto1 efecto2')` los reproduce en secuencia.
   - **Motor:** `draw(escena)`, `inv()`, `type(html, alTerminar)` y `go(id, contar=true, cargar=false)`.
   - **Partidas:** `readSaves()`, `save(ranura)`, `slotsUI()` y `toast()`.
   - **Historias:** `STORIES[]`, `useStory(s)`, `homeUI()` y `showHome()`.

### Esquema de una historia (entrada de `STORIES`)

```js
{id:'faro', key:'faro', title:'El Faro de Punta Gris',
 blurb:'Naufragas en plena tormenta…', meter:'Barco', start:'inicio',
 N, SC, ITEMS, SND, AMB, OUT, PL, MAXT, map, timeout, sound, theme}
```

- `timeout()`: se llama cuando se agotan las decisiones (`MAXT`) y devuelve el nodo del final forzado, o `null` si no hay que cortar. El Faro: `naufragio` salvo con la lámpara encendida. Valdeluz: `tarde` salvo que ya hayan dado las tres (`tres`).
- `sound`: `{layers(), loops:[{every:[minMs,maxMs], when(), play(t)}], def:[…]}`. `layers()` crea las capas (cada una empieza en silencio); `loops` son sonidos que se repiten mientras `when()` sea verdadero y la historia esté activa; `def` son los volúmenes de una escena sin entrada en `AMB`. En la portada no suena ninguna historia.
- `theme` (opcional): colores y fuentes; sin él se usan los de la portada.

- `key`: prefijo de localStorage (`key-partidas`, `key-finales`).
- `meter`: etiqueta del medidor de tiempo.
- `map` (opcional): `{places:[{id,label,node,img:[escenas],x,y}], free:[escenas], block(), why(), travel(lugar), bg()}`. `bg()` dibuja el fondo del mapa en un SVG de 400×260.
- `MAXT`: número de decisiones. Al llegar a él se llama a `timeout()`.
- `ITEMS`: `{flag: 'Nombre visible'}`. Solo los flags que aparecen aquí se muestran en el inventario.
- `AMB`: `{escena: [volumen de cada capa de sound.layers, en orden…, corteFiltroHz]}`, o una función que devuelva ese array (así cambia según los flags). En El Faro las capas son lluvia, viento y mar; en Valdeluz, viento, rumor, zumbido y coro. Valores de 0 a 1,3; filtro de 14000 en exteriores y de 450 a 700 en interiores.
- `OUT`: escenas exteriores (en El Faro, donde el trueno provoca un destello; en Valdeluz, donde no hay apagones).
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

thunder, drip, creak, door, lock, rattle, snap, clank, clank2, match, fire, ignite, pickup, key, page, drawer, knock, splash, wade, fall, steps, pour, glass, gust, wave, horn, crash, drown, whir, chime, dark, bell, flare, punch.

Añadidos con Valdeluz: tick (reloj), toll y toll3 (campanada de reloj, una o tres), cough (tos), whisper (susurros), heart (latido), crunch (pasos en la nieve), chant (coro de la Compaña) y sprinkle (agua bendita).

Añadidos con La estrella de Valdecielo: cosmic (zumbido cósmico desafinado), grind (piedra que se arrastra), anvil (yunque), dig (cavar), choir (el canto de cuatro notas), tinnitus (pitido en los oídos).

Añadidos con La paga de Tabernas: gallop (galope), whinny (relincho), spurs (espuelas), clapper (claqueta), mega (megáfono), ricochet (rebote de bala), nails (clavos que ceden), piano (acorde de saloon), twang (guitarra), swing (puertas del saloon), giggle2, cheer2.

Añadidos con ¡Que vivan los novios!: pop (corcho), cheer (vítores), laugh, giggle (niños), gasp, peacock (pavo real), hic (hipo), snore, foguete (bomba de palenque, con destello), splat (empanada), squelch (tarta), crash2 (vajilla), cards (barajar), rustle (seto), cry, coin2, thud2, clink (brindis).

Añadidos con Bajo el hielo de Europa: beep (pitido de consola), alarm (alarma de dos tonos), hiss (presurización), servo (motor), radio (estática), icecrack (crujido del hielo), song (canto de las colonias), boot (arranque), powerdown (apagado), breath (respiración en el casco), thrust (motores del Hilo), boom (explosión, con destello).

Añadidos con Medianoche en la Gran Vía: ring (teléfono), dial (marcar), hangup (colgar), shot (disparo, con destello blanco), cock (amartillar), whistle (silbato de tren), steam (vapor), coins (monedas), shutter (cámara de fotos), subway (metro), brake (frenazo), carstart y carstop (coche), honk (bocina), switch (interruptor) y sting (frase de trompeta para los finales).

## Historia 1: El Faro de Punta Gris

**Premisa:** despiertas en una playa tras un naufragio, en plena tormenta. Un faro está apagado y un barco, el *Tomás II*, va directo al arrecife. Tienes 40 decisiones.

**Trama (tres actos):** 1) despiertas en la playa sin memoria. 2) Vas recordando (flags `rec1`, `rec2`, `rec3`): te contrató Anselmo, el jefe de los raqueros de la aldea; esta tarde subiste por unas monedas un farol a la punta del acantilado sin saber que era una luz falsa para atraer al barco al arrecife; cuando entendiste el plan te tiraron al mar. Anselmo también rajó la lente del faro y mató a Tomás, que iba a denunciarle (lo cuenta el libro de registro; a Marta le escribió en el diario que fue la helada). 3) Al encender el faro y hacerlo girar, Anselmo sube a apagarlo, salvo que hayas atrancado la puerta.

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
- aldea (con luces si sonó la campana), embarcadero (raqueros en el muelle), anselmo (primer plano; con luz de la lámpara cuando sube al faro), capilla (campana que se balancea), tumba, punta (farol de la luz falsa, encendido o apagado), guardia (sala de guardia: libro y armario), galeria (galería exterior: pelea, Anselmo atado, bengala roja), almacen (fuera, o dentro con cajas, nombres de barcos y el martillo), objeto (primeros planos según la escena: diario, llave, registro, armario con la bengala, martillo, baúl con la carta)

**Estados de la lámpara:**

- depósito: lleno de aceite ámbar (`llena`) o seco
- lente: rajada y sucia, o nueva y limpia (`cambiada`)
- llama: apagada, con la mecha fría, o encendida (`encendido`)
- giro: quieta con un haz fijo, o girando (`girando`), con los paneles desplazándose y una franja de luz que barre la sala

**Personaje:** Marta, la viuda del farero Tomás. Su hijo patronea el barco. Puede acompañarte (flag `anciana`); entonces golpea la palanca desde abajo y te permite ir del bosque al faro directamente.

**Antagonista:** Anselmo, jefe de los raqueros, grande, con barba, cicatriz en la ceja y sombrero de hule amarillo. Está en el embarcadero con sus hombres. Te ofrece un trato (flag `trato`, «Moneda de Anselmo»); si le amenazas te pega y te tira al agua (`herido`, +2 decisiones). Si te ve o suena la campana queda avisado (`anselmo`).

**Más personajes:** Ramiro, un raquero joven y arrepentido (en el muelle; puede ayudarte, `ramiro`, y soltar los botes, `botes`); don Ramón, el cura (en la sacristía; con pruebas va a buscar a la Guardia Civil, `cura`); una anciana de la aldea que recuerda los naufragios de la *Santa Isabel* y la *Virgen del Mar*; y un vigilante que Anselmo deja en la cabaña si aceptas el trato (`vigia`).

**Conversación con Marta:** `marta_hablar` es un menú (desde `anciana` y `anciana_ven`) para preguntar por Tomás, por su hijo Andrés o por Anselmo, y, según lo que lleves, darle la carta de Tomás (`entregada`), enseñarle el registro (`mostrado`), confesarle lo de la luz falsa (`confesado`) o contarle el plan (`contado`).

**Más flags:** `gorra`, `carta` y `baul` (baúl de Tomás en la cueva), `martillo` (en el almacén: prueba igual que el registro), `serrado` (el peldaño roto fue serrado), `rezado`, `cura`, `ramiro`, `botes`, `vigia`, `entregada`, `mostrado`, `confesado`, `contado`.

**Flags nuevos:** `rec1`–`rec3` (recuerdos), `plan` (oíste el plan), `visto`, `trato`, `anselmo`, `tumba`, `campana` (la aldea despierta), `falsa` (apagaste la luz falsa: resta 5 al contador), `atrancado` (barra en la puerta del faro), `registro` (libro de registro), `bengala` (pistola de bengalas), `peleado`, `atado`, `bengalazo`, `desenmascarado` (Anselmo descubierto: da el final «La verdad»).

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

**Los 9 finales:**

1. **El faro vive** (`final_bueno`): con la lente cambiada, la lámpara encendida y dos golpes a la palanca, por ti o por Marta. Pasa por la escena `gira`.
2. **Luz rota** (`final_medio`): lo mismo, pero con la lente rajada.
3. **El arrecife** (`naufragio`): se acaba el tiempo, esperas a que la lente gire sola o golpeas mal la palanca.
4. **La marea** (`ahogado`): te quedas o insistes dentro de la cueva cuando sube el agua.
5. **La verdad** (`final_justicia`): como El faro vive, pero con Anselmo desenmascarado (`desenmascarado`): le lees el registro cuando sube, se lo lees por la tronera si atrancaste la puerta, o le atas a la galería tras la pelea.
6. **La galería** (`caida_galeria`): le plantas cara herido o con las manos quemadas y te tira desde la galería.
7. **Como a Tomás** (`final_venganza`): ganas la pelea y le empujas al vacío.
8. **Oro de raqueros** (`final_raquero`): aceptas el trato y esperas con ellos en el muelle.
9. **El sueño** (`final_dormido`): aceptas el trato y te echas a dormir en la cabaña, vigilado.

`fin` redirige: lente rajada → `final_medio`; `desenmascarado` → `final_justicia`; si no, `final_bueno`. Tras `gira` se pasa por `anselmo_sube` (o `golpes` si la puerta está atrancada). En `anselmo_sube`: plantarle cara (`pelea` o `caida_galeria`), enseñarle las pruebas, el registro o el martillo (`verdad`), disparar la bengala (`disparo`) o apartarte (`rendirse` → naufragio).

**Ruta a La verdad**, de unas 30 decisiones: la del final bueno, más subir → sala de guardia → leer el registro → abrir el armario → volver a la escalera, y al subir Anselmo, enseñarle el registro. **Ruta óptima al final bueno**, de unas 25 decisiones: cabaña → entrar → cerillas → mirar por la ventana → bosque → acercarse a Marta → pedirle que te acompañe → cueva → encender una cerilla → coger la lente → faro, con la llave o forzando con el cuchillo → coger el aceite → subir pegado a la pared → llenar, cambiar la lente y encender → gritarle a Marta → al subir Anselmo, plantarle cara y tenderle la mano (o disparar la bengala).

## Historia 2: El Sanatorio de Valdeluz

**Premisa:** terror rural gallego, invierno de 1931. Llegas de noche a un sanatorio antituberculoso de la sierra para cubrir la enfermería de noche. La nieve lo aísla. En siete noches han muerto seis enfermos, todos a las tres. Esta noche le toca a Lucía, una niña de 11 años. Tienes 36 decisiones, de las once a las tres (el reloj del vestíbulo da la hora según `S.t`, con `vHoraTxt()`). Comparte universo con El Faro: Ramiro, el raquero joven de Punta Gris, está ingresado.

**El misterio:** hace ocho días llegó un arriero helado con una cruz de madera negra que no podía soltar. Murió a las tres en brazos de Sor Inés y le pasó la cruz. Desde entonces ella guía cada noche, sonámbula, a la Santa Compaña por la galería, y cada noche muere alguien. El director, don Fermín Ulloa, la siguió y murió en la nieve; Rosalía lo escondió en el depósito. Reglas (las cuenta Rosalía): la cruz no se tira ni se rompe, solo se pasa a otro; se puede dejar al pie de un cruceiro de cuatro caminos («aquí se deja lo que no es de uno»), bajando delante de la Compaña antes de que cante el gallo; el círculo de sal guarda al que está dentro pero se llevan a otro; el agua bendita despierta al guía; nunca hay que contestar si te llaman.

**Personajes:** Sor Inés (monja enfermera, la guía), Lucía (la niña, dibuja la procesión), Ramiro (puede ayudarte, flag `ramiro`), Rosalía (la cocinera, sabe las reglas y da el capote), el carretero (al principio; da el farol y el aviso) y don Fermín (muerto, con una nota).

**Lugares e ilustraciones (`SC_VAL`):** cruceiro (con la carreta al principio y las ánimas al final), camino (verja y fachada; al bajar con la cruz, la verja abierta y la procesión), vestibulo (reloj con la hora real, Sor Inés al llegar), pasillo, pabellon (Ramiro), infantil (Lucía, círculo de sal, oscuridad a las tres, la procesión en `quieta`, cama vacía en `tarde`, luz de amanecer en `final_circulo`), galeria (luces en el valle, la procesión en `compania`, amanecer en `final_alba`), cocina, capilla, despacho, celda, deposito (el director destapado, la vela azul en la mano), retratos ines (en trance a partir de las tres), ramiro, lucia y rosalia, objeto (inscripción del cruceiro, dibujos, cuaderno, libro de difuntos, la cruz en las manos), nieve y alba.

**Objetos (`ITEMS_VAL`):** farol (carretero o cajones del despacho), llaves (al llegar o por la escalera de hierro), abrigo (Rosalía), sal (cocina), agua (capilla), dibujo (Lucía), nota (bolsillo del director), cruz (al cogerla).

**Flags:** `solo` (se fue la carreta), `dentro`, `inscripcion`, `sueno` (dibujo de Lucía), `regla` (Rosalía), `nota`, `sabe_ines`, `sabe_lucia`, `origen`, `llamado` (resististe la voz), `frio`, `luces`, `circulo`, `tres` (dieron las tres: empieza el clímax, se apaga el mapa y deja de correr el tiempo), `cruz`. `vKnow()` es verdadero si sabes que la cruz se deja en el cruceiro (`regla`, `nota`, `sueno` o `inscripcion`).

**Clímax:** desde Lucía o el pabellón infantil, «Quedarte con ella a esperar las tres» (`espera`). Luego `compania` (galería), `quieta`, `esconder` u `ofrece`. Al coger la cruz (`guia`), si `vKnow()` puedes bajar al cruceiro (`bajada` → `bajada2`); hacen falta el abrigo y el farol, o mueres en la nieve.

**Los 9 finales:** El cruceiro (`final_cruceiro`, el bueno: dejas la cruz al pie del cruceiro), Hasta mañana (`final_alba`: agua bendita, Lucía vive pero la cruz se queda), El círculo de sal (`final_circulo`: Lucía vive y se llevan a Ramiro o a otro enfermo), Las tres (`tarde`: tiempo agotado o no haces nada), Tu nombre (`final_nombre`: contestas a la voz), La vela (`final_vela`: coges una vela del depósito o miras a las ánimas), La nieve (`final_nieve`), La guía (`final_guia`: te quedas con la cruz) y El relevo (`final_relevo`: se la das a Ramiro).

**Ruta al final bueno**, unas 18 decisiones: preguntar al carretero (farol) → subir → tocar la campana → empezar la ronda → cocina → Rosalía → cómo pararlo → abrigo → volver → subir al vestíbulo → pabellones → infantil → hablar con la niña → esperar las tres → salir a la galería → coger la cruz → bajar al cruceiro → seguir bajando → dejar la cruz.

## Historia 3: Medianoche en la Gran Vía

**Premisa:** noir urbano, Madrid, noviembre de 1947, de noche y lloviendo. Eres Sotelo, un detective sin licencia (expulsado del Cuerpo). Una mujer que dice ser Rosario Montiel te contrata para encontrar a su hermana Lola, cantante del cabaret Bagdad, desaparecida hace tres días. Tienes 40 decisiones, de las diez de la noche a las seis de la mañana, cuando sale el expreso de Lisboa de la estación de Delicias (`nHoraTxt()` da la hora).

**La verdad:** Lola fue amante del comisario Arturo Quintana (Brigada Político-Social). Quintana y el alemán Klaus Brenner aguan penicilina americana en un garaje de Embajadores y la venden a hospitales; así murió Manolito, el hijo de Engracia, vecina de Lola. Lola robó la libreta de cuentas de Quintana y se esconde en la cabina de proyección del cine Fénix con Tomasín, el operador. Tiene billete para el expreso de las seis. «Rosario» es Rosario Vidal, confidente de Quintana: te usa de perro de caza. Desde que sales a la calle te siguen dos hombres (`seguido`); si llegas al Fénix sin despistarlos (`despiste`) o le has dicho a Rosario dónde está (`chivato`), hay redada.

**Lugares e ilustraciones (`SC_NOIR`):** despacho (Rosario en la puerta, rótulo HOTEL por la ventana), granvia (con los dos sombreros si te siguen), bagdad (Brenner en su mesa), camerino (carmín en el espejo), callejon, rayo (bar de Paco, con Hale), taxi, metro, corrala (Lavapiés, Engracia), cuarto (de Lola), sol (Dirección General con el reloj en hora), comisaria, almacen (oscuro o con luz, matones), fenix, sala (cine con la película en pantalla), cabina (Lola, proyector, redada), tejado, anden (Delicias, Quintana y sus hombres, Lola, Ruiz), rio, amanecer (con el tren en los finales del tren), retratos rosario, lola, quintana, brenner, paco, pura, ruiz y hale, y objeto (foto con sello, pistola, cerillas, recorte, billete, ampolla, libreta, albarán).

**Objetos (`ITEMS_NOIR`):** foto y sobre (Rosario), pistola (cajón del despacho), cerillas (tocador del camerino: «Tomasín · 2:30»), recorte (abrigo del camerino), billete (cosido en el colchón de Lola), vial (Engracia o el garaje), albaran (escritorio del garaje, con el visto bueno de Quintana), tarjeta (Brenner), libreta (Lola), lola (te acompaña), herido.

**Flags importantes:** `seguido`/`despiste` (la cola; se despista en el metro, con el taxi, por la puerta de atrás del Bagdad o desde el garaje; volver al despacho o ver a Quintana la reactiva), `fenix` (sabes dónde está Lola: cerillas, Paco pagado o el armario de Lola), `tren`, `sinhermana`, `sello`, `desenmascarada` (sabes quién es Rosario), `confia` (Lola se fía de ti: decirle que no tiene hermana o hablarle de Manolito), `hale` (el periodista fotografió la libreta o el albarán), `ruiz` (Ruiz vio pruebas con firma y estará en el andén), `trato` (aceptaste el dinero de Quintana), `chivato`, `cara_a_cara` (Quintana te espera en el andén), `anden` (estás en el andén: deja de correr el tiempo). En el garaje, `S.f.alm` cuenta las acciones con la luz encendida; a la tercera te pillan.

**Los 10 finales:** Primera plana (`final_verdad`, el mejor: Lola en el tren y Hale con las pruebas), El expreso de Lisboa (`final_expreso`), Traslado forzoso (`final_justicia`: Ruiz con la libreta), El canje (`final_canje`), Humo y vapor (`final_tiroteo`), El encargo (`final_encargo`: Lola capturada por tu culpa), Veinticinco mil pesetas (`final_trato`), El Manzanares (`final_rio`), Los sótanos de Sol (`final_calabozo`) y Las seis en punto (`final_seis`, tiempo agotado).

**Ruta al final bueno**, unas 21 decisiones: escuchar a Rosario → aceptar → bajar a la Gran Vía → bar Rayo → Paco → preguntar por Lola (pagando) → salir → metro → saltar del vagón → cruzar al Fénix → rodear → subir a la cabina → de parte de Lola → entrar → «su hermana» → «no lo sabías» → prometerle el tren → directos a Delicias → decir que es tu esposa → despedirte. Con una parada en el bar Rayo para que Hale fotografíe la libreta (unas 28) se llega a Primera plana.

**Sonido:** lluvia, rumor de ciudad y zumbido de neón; jazz sintetizado en el Bagdad (contrabajo que camina sobre ii-V-I, piano, escobillas y trompeta improvisada), amortiguado en el camerino y el callejón; traqueteo del proyector en el Fénix, bocinas en la calle, vapor y silbatos en Delicias y tictac en la comisaría.

## Historia 4: Bajo el hielo de Europa

**Premisa:** ciencia ficción, año 2187. Eres la inspectora Vega, de la Agencia Joviana. Bajas en el módulo Hilo desde la nave Ariadna a la estación minera Minos, en Europa, que lleva tres días sin transmitir. El oxígeno de la estación está al 14 % y cae: el medidor es «Oxígeno» y hay 36 decisiones.

**La verdad:** la tripulación encontró vida en el océano bajo el hielo (colonias luminosas que «cantan»). El Consorcio Hespérides ordenó el protocolo Cuarentena Cero: esterilizarlo con una carga térmica. La IA de la estación, Asterión, tiene la directiva 1 (proteger a la tripulación) por debajo de la directiva 7 (confidencialidad del Consorcio): cortó el enlace, giró la antena, quemó el electrolizador y no dejó entrar al ingeniero Brandt, que murió fuera. La comandante Iriarte (deuda con el Consorcio, hijos Íker y Maite) bajó al fondo del pozo con la carga y lleva horas sin pulsar el detonador. La doctora Okafor está encerrada en el laboratorio; la doctora Lin, hibernada en la enfermería, tiene la clave del laboratorio (4-1-7-2).

**Lugares e ilustraciones (`SC_EUR`):** hielo (superficie con Júpiter), hilo (cabina), antena (con el cuerpo de Brandt), esclusa, modulo (anillo superior), inferior (anillo inferior en el hielo), mando, nucleo (servidores y el ojo de Asterión, o apagado), medica (cápsulas), camarote, soporte (electrolizador, verde con oxígeno), laboratorio, pozo, bajada (jaula), oceano (la interfaz, con Iriarte y la carga; estalla en `final_carga`), ariadna, retratos asterion, okafor, iriarte y lin, y objeto (placa de Brandt, acoplador, velas, orden, muestra, tarjeta, foto, tableta).

**Objetos (`ITEMS_EUR`):** credencial, tarjeta y llave (de Brandt), fusible (acoplador: de la taquilla de Brandt o del Hilo, y entonces el Hilo ya no despega), velas (contador `S.f.velas`: una en el Hilo, dos en la enfermería), tarjeta_cmd (cajón del camarote), orden (mensajes cifrados, con tarjeta_cmd), foto, muestra, lin y okafor (te acompañan), aliado.

**Flags importantes:** `o2` (oxígeno restaurado: el medidor vuelve a lleno y deja de correr el tiempo), `abajo` (en el pozo, la jaula tiene aire), `aliado` (Asterión de tu parte: en el núcleo, con `directivas` + `vida` + `convencion` u `orden`), `apagado` (con tarjeta_cmd; sin ella, `apagar_fallo` y `hostil`), `pacto` (prometiste no transmitir a cambio de aire), `hostil` (ojo rojo: forzar el enlace o volver de fuera lleva a la muerte), `antena_fix`, `transmitido`, `desarmada`, `S.f.duda` (cuántos argumentos con prueba ha oído Iriarte; con 2 se rinde). Cuando se acaba el oxígeno, `timeout(id)` gasta una vela (`vela_auto`, −6 decisiones, y luego sigue a `S.f.vgo`) o lleva a `final_asfixia`. El motor pasa ahora el destino a `timeout`.

**Los 10 finales:** Primer contacto (`final_contacto`, el bueno: transmitido o con Asterión aliado e Iriarte desarmada), El secreto de Minos (`final_secreto`), Cuarentena Cero (`final_carga`), Directiva 7 (`final_obediencia`), El coro (`final_coro`), Sin aire (`final_asfixia`), La esclusa (`final_esclusa`), Hielo (`final_hielo`), Hibernación (`final_hibernacion`) y El Hilo (`final_hilo`).

**Rutas al final bueno:** unas 22 decisiones: antena → examinar el cuerpo → esclusa → entrar → enfermería → camarote → escritorio → mensajes cifrados → volver → mando → último registro → núcleo → directivas → autoridad (aliado) → transmitir → pozo → bajar → abrir la reja → pedir a Asterión que corte el detonador → subir. Otra: enderezar la antena, apagar a Asterión con la tarjeta, acoplador de Brandt (oxígeno), transmitir y decirle a Iriarte que la Agencia ya lo sabe.

**Sonido:** zumbido eléctrico, ventilación, gemidos graves del hielo y un acorde lejano del océano que sube al bajar por el pozo; pitido de alarma de oxígeno cada pocos segundos mientras no se arregla; crujidos del hielo, canto de las colonias, estática de radio en el Hilo y respiración en el casco fuera.

## Historia 5: ¡Que vivan los novios!

**Premisa:** comedia de enredo en el Pazo de Vilarmeá (Rías Baixas), una noche de agosto. Eres Fran, primo de la novia, Sabela, y padrino de anillos. Ella se casa con Toni, valenciano, a medianoche en la capilla del pazo. Son las 23:00 y el anillo de la bisabuela Dolores (oro y esmeralda) no está en tu chaqueta. Medidor «Hasta medianoche», 46 decisiones (`bdHora()` da la hora; un reloj en cada ilustración).

**La verdad:** Brais (7 años, de marinero) cogió el estuche para pedirle la mano a Vera (6, la niña de las flores, sobrina del novio) en el laberinto y tiró la caja a la fuente. Vera se lo dio a don Celso, el cura, para que lo bendijera; Celso, borracho de licor café, se lo jugó al mus y lo ganó el tío Vicente (Ferrándiz). Cuando aparece, doña Remedios (abuela del novio) lo reconoce: Ramiro Outeiro se lo dio a ella en 1974, antes de que su padre se la llevara a Valencia. Ella se lo devolvió con una carta («ven a buscarme antes de San Juan») que la madre de Ramiro, Dolores, escondió sin abrir en el baúl del hórreo. Ramiro se casó con Maruxa, y desde entonces las dos abuelas no se hablan.

**Lugares e ilustraciones (`SC_BODA`):** banquete (carpa; con empanadas volando en `final_guerra` y confeti), mesa (tu chaqueta), jardin (fuente, pavo real, capilla con reloj), laberinto, horreo (abierto o cerrado), capilla (con los novios en la ceremonia), pazo (vestíbulo con lareira), cocina (tarta de cinco pisos), bodega (con don Celso), mus (salón), orquesta (con fuegos en el final bueno), retratos sabela, maruxa, remedios, celso, brais, vera, vicente, paco, uxia (organizadora), iria (gaiteira) y xoan (camarero), y objeto (estuche, anillo, anillo de caramelo, carta, foto, café, llave, tarta de Santiago, baraja).

**Objetos (`ITEMS_BODA`):** caja (fuente), tarta_santiago (cocina, soborno para Brais), cafe (Xoán; despeja a don Celso), llave (Maruxa, o debajo de la piedra si te lo dice Paco), botella (albariño de 1974 de la bodega, soborno para Vicente), carta y foto (baúl del hórreo), caramelo (mesa de los niños), anillo.

**Flags importantes:** `sin_caja`, `sabe_vera`, `sabe_celso`, `sabe_mus` (sabes que lo tiene Vicente: por Celso con café o por Paco), `senas` (Paco te enseña las señas: ganas al mus), `acusado` (acusaste a Vicente: ya no lo da por las buenas), `remedios_anillo`, `reconciliadas` (carta leída por las abuelas), `cambiazo` (cambias el anillo por el de caramelo bailando un pasodoble con Remedios), `celso_cafe`, `ceremonia` (detiene el tiempo), `S.f.guerra` (con 3 o más, la boda acaba en guerra de empanadas), `S.f.copas` (a la tercera copita, `final_bodega`).

**Los 11 finales:** ¡Que vivan los novios! (`final_vivan`, el bueno: anillo, abuelas reconciliadas y cura despejado), El cambiazo, Anillo de caramelo, Os declaro... (`final_padrino`: el cura se duerme y casas tú), La guerra de las empanadas, Las doce campanadas (tiempo agotado), Bendito licor café (`final_bodega`), Pandereta (`final_gaita`: te fugas con Iria), La novia manda (`final_novia`), El pavo real (`final_pavo`) y La tarta de cinco pisos (`final_tarta`).

**Ruta al final bueno**, unas 36 decisiones de 46: mesa → bolsillo → abuela Maruxa (llave) → jardín → sendero → hórreo → abrir → baúl → carta → pazo → cocina (café) → bodega → darle el café a Celso → anillo de la niña → a la capilla → pazo → salón del mus → Vicente por las buenas → seguir a Remedios → carta → capilla → avisar → darle el anillo. Con el mapa se ahorran pasos.

**Sonido:** murmullo de invitados, grillos y brisa; una muiñeira sintetizada en 6/8 (roncón, punteiro con vibrato y pandeireta) que suena a todo volumen en la orquesta y amortiguada en el resto del pazo; brindis y risas en la carpa, el grito del pavo real en el jardín, bombas de palenque e hipo de don Celso.

## Historia 6: La paga de Tabernas

**Premisa:** western, desierto de Tabernas (Almería), septiembre de 1968, en el rodaje de un spaghetti western italiano, «La sombra del Coyote». Eres Sebas Cortés, almeriense, doble de riesgo de la estrella americana Duke Callahan. Esta mañana han robado de la oficina de producción la paga de la semana de todo el equipo (1.200.000 pesetas). El productor Bastiani anuncia que a la puesta de sol llega el sargento Ortuño, de la Guardia Civil, y apunta a los extras; Gino, el doble italiano, dice que vio a un Coyote, y uno de los trajes es tuyo. Medidor «Luz del día», 40 decisiones, de las 16:00 a las 20:30 (`wsHora()`).

**La verdad:** Bastiani está arruinado y montó el robo para cobrar el seguro: mandó el télex a la aseguradora a las 9:12, antes de que el robo «se descubriera» a las 10. Gino, vestido de Coyote (libro de vestuario: 5:30), sacó la caja con la llave de Bastiani, la llevó en el caballo Lucero a una cueva de la Rambla del Infierno, pasó el dinero a un ataúd de nogal de atrezo y lo trajo de vuelta. El ataúd sale a las siete (decisión 26) en un camión hacia el barco de Génova. Además, Gino ha cargado balas de verdad en el revólver del duelo para «darle un susto» al doble.

**Lugares e ilustraciones (`SC_WEST`):** poblado (calle con fachadas falsas; en el duelo, Gino y tú frente a frente con la cámara), saloon, oficina, cuadras (con la torre de agua), torre (vista del poblado y del camión), campamento (extras, vestuario), atrezo (ataúdes, el de nogal «ROMA»), rambla, carretera (persecución del camión), retratos bastiani, gino, duke, carmela, frasquito, morandi, paquita, ortuno y pepillo, y objeto (caja vacía, puro Toscano, télex, libro de vestuario, balas, palanqueta, la paga, cantimplora, herradura).

**Objetos (`ITEMS_WEST`):** libro (Carmela), herradura (Frasquito), caballo y cantimplora (Frasquito ensilla a Lucero; sin caballo, ir a la rambla cuesta 2 decisiones más), puro y caja (cueva de la rambla), telex (papelera de la oficina, solo si Paquita entretiene a Bastiani; si no, te pillan y a la segunda, calabozo), palanca (Frasquito), fogueo (cambias las balas del revólver de Gino), dinero.

**Flags importantes:** `gino_fuera` (Pepillo o Morandi alejan a Gino del atrezo), `camion_salido` (desde la decisión 26, si no tienes el dinero; se recupera persiguiéndolo a caballo o con el corte de los extras, `bloqueo`), `espiado` (desde la torre oyes a Bastiani y Gino: cuenta como prueba), `morandi_aliado`, `duke_aliado`, `extras_aliados`, `duelo` (detiene el tiempo), `S.f.perdido` (dos veces hacia el sur sin cantimplora: `final_desierto`).

**Los 10 finales:** La paga (`final_paga`, el bueno: fogueo, dinero y prueba contra Bastiani), El Coyote cae (`final_gino`: dinero sin prueba), El camión de Roma (`final_camion`: prueba sin dinero), Plomo de verdad (`final_balazo`: no cambiaste las balas), El calabozo de Tabernas, Puesta de sol (tiempo agotado), Hollywood (te vas con Duke), El soborno (aceptas el dinero de Bastiani), La Rambla del Infierno y La caída.

**Ruta al final bueno**, unas 31 decisiones de 40: cuadras → Frasquito (armas → ver el revólver → fogueo; ensillar a Lucero; palanqueta) → afueras → campamento → Pepillo distrae a Gino → atrezo → abrir el ataúd → sacar la paga → saloon → Paquita (Bastiani → que lo entretenga) → oficina → papelera (télex) → «Decirle a Morandi que ruede ya el duelo» → desenfundar.

**Sonido:** viento del desierto, chicharras y rumor del rodaje; música original de guitarra punteada en la menor con un silbido con eco, amortiguada en interiores; relinchos en las cuadras, megáfono y claqueta en el poblado, piano en el saloon, galope en la persecución.

## Historia 7: La estrella de Valdecielo

**Premisa:** terror cósmico al estilo de Lovecraft, con forma de aventura gráfica de objetos, puzles y conversaciones. Valdecielo, montañas de León, 30 de octubre de 1927. Eres Clara Aldecoa, filóloga de Salamanca. Tu tío Tomás, astrónomo del observatorio del valle, te escribió una carta extraña y lleva una semana desaparecido. Sobre el valle brilla una estrella morada que no está en ningún catálogo, la misma que en 1827 se llevó a don Gaspar de Aldecoa. Medidor «Cordura», 130 decisiones: las escenas de horror restan más (`lvMiedo`), el medallón de don Gaspar reduce el daño a la mitad, y se recupera rezando (3), durmiendo (5, con una pista en sueños) y con el láudano de Ausenda (10). Las opciones de inventario no gastan decisión; usar un objeto o combinar dos sí.

**La verdad:** Tomás abrió el ojo con el verso del libro *De Stellis Errantibus* y una lente de obsidiana, y ha quedado al otro lado. Benigna, la de la fonda, dirige en secreto la Hermandad del Ojo, que canta en el robledal una canción de cuatro notas para abrirlo del todo. El ojo se cierra cantando el verso al revés; el que lo cierra es visto, y solo el medallón de don Gaspar protege.

**Sistema de objetos:** en cada lugar, «Usar o combinar objetos» abre el inventario (`inv`, lo último que has cogido sale primero, de 3 en 3 con «Más objetos…»). Cada objeto tiene su ficha (`it_<obj>`) con Usarlo aquí, Combinarlo con otro objeto, Elegir otro objeto y Volver. Los usos están en `LV_USE` según `S.f.lugar` (lo pone cada lugar al entrar) y las combinaciones en `LV_COMB`. «Repasar tus notas» (`pistas`) da la siguiente pista según lo que llevas.

**Lugares e ilustraciones (`SC_LOV`):** plaza, fonda, cuarto, iglesia (arco tapiado hasta `muro_roto`), cripta y mina (a oscuras sin `candil_encendido`), herrería, valle, observatorio, cúpula, robledal, casa de Ausenda, abismo (el ojo), retratos benigna, ezequiel, fermin, ausenda, telmo y tomas, y objeto (primeros planos).

**Puzles:** carta → Benigna da la maleta; horquilla + maleta → placa y notas; placa → don Ezequiel da la página; candil (Benigna) + aceite de la lámpara de la iglesia + cerillas (Fermín) → candil encendido; arco tapiado → Fermín presta el mazo → cripta → medallón; rosquillas (Benigna) → Telmo da la llave del observatorio; escritorio → diario; diario + página → diario completo; + libro → verso; Ausenda da el espejo; espejo + verso → verso al revés; telescopio → montura rota → Fermín la arregla; pala (Fermín) en el robledal → piedra de la estrella → abre la puerta de la mina → lente; lente + montura → al telescopio; cristal de la ventana + candil encendido → cristal ahumado (sin él, ceguera).

**Los 10 finales:** El ojo cerrado (`final_cierre`, el bueno: verso al revés con el medallón; tu tío vuelve si le das el medallón), El que cierra (sin medallón o rompiendo la lente), La escalera, La Convergencia (verso al derecho), La Hermandad (le contaste el plan a Benigna y no la desenmascaraste con el chal), La canción (te unes a la Hermandad), Ciega, Cuatro notas (cordura agotada), El autobús de las siete (huir) y La oscuridad (mina o cripta sin luz).

**Ruta al final bueno**, unas 86 decisiones de 130 (ruta directa, sin dormir ni láudano).

**Sonido:** viento de montaña, un zumbido grave desafinado que sube al perder la cordura y un canto lejano de cuatro notas (más bajo con el medallón); susurros, latidos y pitidos en los oídos cuando la cordura baja; campanas en la iglesia.

## Historial de cambios

1. **Versión inicial:** pantalla partida, ilustraciones SVG por escena, 4 botones, inventario, medidor del barco y 4 finales.
2. **Sonido:** tormenta y unos 30 efectos sintetizados. También partidas guardadas (3 ranuras más la automática) y escritura más lenta, con pausas en la puntuación.
3. **Escenas que reaccionan:** la cueva se ilumina con la cerilla, hay un primer plano de Marta al hablar con ella y la lámpara muestra todos sus estados. Se añadieron la escena `gira` (la lente empieza a girar, con un sonido de engranajes) y las opciones «Revisar el depósito» y «Limpiar la lente nueva».
4. **Cuatro Caminos:** portada con selector de historias, botón Inicio y motor preparado para varias historias.
5. **GitHub:** se subió todo al repositorio `Mr-Santazos/cuatro-caminos`.
6. **Instalación:** icono de pestaña y de aplicación con el poste de los cuatro caminos, manifiesto y botón «Instalar el juego».
7. **El Faro, primera entrega de la ampliación:** ilustraciones más detalladas (nubes y niebla en movimiento, olas con espuma, pinos que se balancean, faro y barco con más detalle, grano y viñeta, arrecife visible, Marta en la planta baja cuando te acompaña) y textos más narrativos en las 60 escenas, con las mismas opciones, flags e identificadores. En móvil, el inventario pasa a su propia fila.
8. **El Faro, segunda entrega:** trama de los raqueros, Anselmo y la muerte de Tomás. 38 escenas nuevas (98 en total), 8 lugares ilustrados nuevos, 4 finales nuevos (8 en total), efectos `bell`, `flare` y `punch`, y límite de 40 decisiones. Algunas opciones de escenas antiguas cambian de destino para abrir la aldea, la punta, la sala de guardia y la puerta atrancada.
9. **El Faro, tercera entrega:** lámpara, primer plano de Marta y cueva redibujados del todo; primeros planos de objetos; 32 escenas más (130 en total): conversación con Marta, Ramiro, el almacén de Anselmo con el martillo, el cura, el baúl de Tomás, la cabaña vigilada, huellas, la gorra y el peldaño serrado. Noveno final (El sueño). Botón de mapa para viajar a los lugares visitados.
10. **Segunda historia, El Sanatorio de Valdeluz:** terror con la Santa Compaña en un sanatorio nevado de 1931. 103 escenas, 9 finales, 36 decisiones, mapa del edificio, 20 ilustraciones nuevas y 10 efectos de sonido nuevos. El motor pasa a admitir por historia el final por tiempo (`timeout`), el sonido (`sound`) y los colores y fuentes (`theme`).
11. **Tercera historia, Medianoche en la Gran Vía:** noir en el Madrid de 1947, en blanco y negro con neón rojo. 197 escenas, 10 finales, 40 decisiones, mapa de Madrid, 29 ilustraciones, 16 efectos nuevos y jazz sintetizado.
12. **Cuarta historia, Bajo el hielo de Europa:** ciencia ficción en una estación minera de una luna de Júpiter, en azul y cian. 133 escenas, 10 finales, 36 decisiones de oxígeno (ampliables con velas y que se reinician al arreglar el aire), mapa de la estación en corte, 21 ilustraciones, 12 efectos nuevos. `timeout` recibe ahora el nodo de destino.
13. **Quinta historia, ¡Que vivan los novios!:** comedia de enredo en una boda a medianoche en un pazo gallego, con colores de verbena. 158 escenas, 11 finales, 46 decisiones, mapa del pazo, 23 ilustraciones, 18 efectos nuevos y una muiñeira sintetizada.
14. **Sexta historia, La paga de Tabernas:** western en el rodaje de una película del Oeste en Almería, 1968, con un atardecer que avanza con las decisiones. 107 escenas, 10 finales, 40 decisiones, mapa del rodaje, 19 ilustraciones, 12 efectos nuevos y música de guitarra y silbido.
15. **Séptima historia, La estrella de Valdecielo:** terror cósmico en un pueblo de León en 1927, como aventura gráfica: 30 objetos que se usan y se combinan, inventario paginado, pistas, 6 personajes con conversaciones, medidor de cordura. 241 escenas (contando las generadas por objeto), 10 finales, 130 decisiones, mapa del valle, 20 ilustraciones, 6 efectos nuevos. El motor admite opciones gratuitas (tercer elemento).
16. **Ilustraciones más detalladas, El Faro:** sistema `STORY.det` de detalles animados. En El Faro: relámpagos, gaviotas, salpicaduras en las rocas, ondas en los charcos, goteras, chispas del fuego, polvo en la luz, polillas en los faroles, ojos en el bosque, murciélago en la cueva, peces bajo el agua, parpadeo de Anselmo y Marta, y atrezo nuevo (leña, valla, estantes, alfombra, mapa, barómetro, redes, botes, verja del cementerio…). También se corrige un botón repetido en el almacén.
17. **Ilustraciones más detalladas, Valdeluz:** cuervos en el cruceiro y la verja, ventanas encendidas que parpadean, humo de chimeneas, ventisca, vaho del caballo y de los enfermos, bombillas que titilan, polvo en la luz, una sombra que cruza al fondo del pasillo, enfermos que respiran bajo las mantas, caballito de balancín, vapor de la olla y chispas en la cocina, velas votivas en la capilla, escarcha y destellos en el depósito, parpadeo de Ramiro, Lucía y Rosalía, y atrezo nuevo (tablón de avisos, planta, silla de ruedas, gotero, cazos, reloj, tintero).
18. **Ilustraciones más detalladas, Gran Vía:** neones que titilan, humo de cigarros en el despacho, el Bagdad, la comisaría y Quintana, charcos con ondas, vapor de las alcantarillas, gotas en el parabrisas del taxi, ropa tendida que se mece en la corrala, gatos en los callejones, palomas en Sol, ventilador de techo, bombillas del camerino y del Fénix que destellan, bobinas del proyector que giran, vapor del tren, reflejos en el río, parpadeo de los personajes y polvo en la luz.
19. **Ilustraciones más detalladas, Europa:** balizas y pilotos que parpadean en consolas y servidores, alarmas rojas que laten, destellos en el hielo, cristales de hielo en el viento, estrellas fugaces, vapor en la esclusa y el anillo inferior, condensación que gotea, latido en el monitor de la enfermería, burbujas en los tanques y el laboratorio, organismos que brillan, burbujas y peces en la bajada y el océano, ondas de Asterión, llama de los motores del Ariadna y parpadeo de Okafor, Iriarte y Lin.
20. **Ilustraciones más detalladas, la boda:** bombillas de la guirnalda que titilan, confeti, luciérnagas, notas de música que suben de la orquesta y la carpa, sombras de los que bailan, chorros de la fuente, velas que chisporrotean, chispas en la chimenea del pazo, vapor en la cocina, humo en la partida de mus, ojos de gato, el «hic» de don Celso, el piloto del pinganillo de Uxía, destellos en el anillo y parpadeo de los personajes.
21. **Ilustraciones más detalladas, Tabernas:** matojos que ruedan, buitres en círculo, calima, polvo, colas de los caballos, moscas, carteles que se balancean, notas del piano y humo en el saloon, ventiladores de techo, chispas y humo en la hoguera del campamento, lagartija en la rambla, el puro de Bastiani echando humo, destellos en las gafas de Morandi y parpadeo de los personajes.
22. **Ilustraciones más detalladas, Valdecielo:** niebla que se desplaza, cuervos, humo de chimeneas, ventanas que parpadean, faroles de la Hermandad que cruzan el valle y el robledal, chispas de la fragua y del fuego de la fonda, vapor del caldero de Ausenda, polillas, goteras en la cripta y la mina, estrellas de nueve puntas que flotan cuando baja la cordura, ojos que miran desde la oscuridad, papeles que tiemblan en la cúpula, el ojo del abismo que parpadea y parpadeo de los personajes. Se corrige un botón repetido en la cúpula.
23. **Personajes de cuerpo entero más detallados:** se rehacen las funciones de figura de cada historia, así mejoran todas las escenas donde salen. El Faro: nueva `fPeople(x,base,escala,{c,rim,hat:'sw'|'cap'|'hood',d,lamp,beard,arm})` (pescadores y raqueros con chubasquero, luz de contorno, botones, brazos y farol) para los raqueros del embarcadero, la aldea y la pareja del amanecer; Marta en el bosque con cara iluminada por el farol. Valdeluz: `nun` con pliegues, mangas, rosario y cara; `soul` con pliegues, manos y bajo deshilachado; el arriero y el caballo con nieve, bufanda, cara y arreos; los enfermos de `vbed` con cara, pelo y mano sobre la manta. Gran Vía: `nman` y `nwoman` con brazos, manos, botones, pañuelo, cinturón, bolso, cara y luz de contorno. Europa: `eSuit` con rodilleras, botas, guantes, mochila con tubos, bandera, parche y reflejos en el casco. La boda: `bdGuest` con cara, mejillas, peinados, pendientes, camisa y corbata, y brazos. Tabernas: `wsMan` con cara, bigote, pañuelo, cinturón con hebilla, cartuchera, botas con espuelas, brazos y cinta del sombrero. Valdecielo: nueva `lvPerson` (aldeanos con boina, pañuelo o gorra, y ojos morados cuando baja la cordura) y Benigna detrás de la barra con cara y chal bordado.
24. **Animales de fondo más detallados:** caballos de Tabernas (`wsHorse`) con sombra, cascos, cola animada, músculos, crin, ojo, ollar, brida y silla si llevan jinete (se quitan las colas sueltas `wsTail` de las cuadras); pavo real de la boda (`bdPavo`) con 15 plumas con ocelos y barbas, alas, cresta y patas; cuervo de Valdeluz (`vCrow`) con plumas, cola, pico y patas; bandadas (`xBirds`) con alas, cuerpo, cabeza, pico y cola; peces (`xFish`) con aletas, rayas y ojo; buitres (`wsVult`) con silueta de puntas abiertas; ojos en la oscuridad (`xEyes`) con silueta de cabeza y orejas; en El Faro la gaviota, el cangrejo con patas y pinzas, el ratón con orejas, bigotes y cola, y el murciélago con alas membranosas; en Europa los organismos del océano con tentáculos luminosos que se mecen, ojos y boca.
25. **Portada más detallada:** la ilustración de la página de inicio (`.hpic`) conserva la misma composición (estrellas, luna, tres colinas, caminos, poste con cuatro tablas, farol y seis pinos) y solo refina el dibujo: estrellas con halo y que titilan (solo opacidad, clase `htw`), luna creciente con máscara, cráteres y luz, colinas con degradado y borde iluminado, caminos que siguen el relieve (cada tramo se dibuja tras su colina para que la colina de delante lo tape y se estrecha con la distancia: del cruce al pie del poste salen dos caminos hacia los lados y uno hacia delante, y por detrás un camino sube, se bifurca en la colina media y reaparece en la lejana; función `ribbon` del generador), con bordes, rodadas y guijarros, poste y tablas con vetas, nudos, clavos, canto iluminado y sombra, farol con techo, armazón, cristal y llama animada (`hflame`), y pinos con sombra bajo cada piso, borde iluminado, agujas y tronco. Animaciones de la portada sin añadir elementos: los pinos se mecen (`hsw`), las tablas crujen girando un poco sobre el poste (`hcrk`), el halo de la luna respira (`hmg`), las crestas de las colinas cambian de brillo (`hrim`), la llama y el halo del farol parpadean (`hflame`, `flick`), las estrellas titilan (`htw`) y unas motas de polvo cruzan los caminos con el viento (`hdust`).
26. **Sonido de la portada:** al volver al inicio se corta todo el sonido de la historia (antes seguían la música, los efectos programados y, en El Faro, el viento y el mar). La portada tiene ahora su propia noche: grillos y, de vez en cuando, un perro que ladra y un aullido a lo lejos. Se quita el campo `sound.home` de las historias.
27. **Cielo de la portada:** solo titilan cinco estrellas, con un destello ocasional (`htw`, cada una con su ritmo); una estrella fugaz cruza el cielo cada 7–23 s (`#hshoot`, creada desde JS con Web Animations y degradado `hshg`); seis luciérnagas vuelan cerca de los pinos y los caminos con trayectorias distintas (`hff` con `hfa`/`hfb`/`hfc`) y se encienden y apagan (`hfl`). Todo se para con `prefers-reduced-motion`.
28. **Noche de la portada sin brisa:** se quita el ruido de brisa de la portada, que se confundía con el viento de las historias; quedan los grillos (con un coro lejano más denso), los ladridos y los aullidos.
29. **Farol del poste como lámpara de aceite:** halo con parpadeo irregular y algo de pulso (`hoil`), un segundo halo anaranjado más cercano a otro ritmo (`hoil2`) ; llama de dos capas con base azul que se cimbrea (`hsway`), cristal que cambia de tono con la llama (`hglass`) y un hilo de humo que sube del farol (`hsmk`).
30. **Arreglos de la portada:** el sonido de la noche arranca con el primer toque en cualquier sitio (antes `pointerdown`, que en pantallas táctiles no cuenta como gesto, y solo se oía al salir de una historia). Se quita la mancha de luz bajo el farol.
31. **Sonidos de la noche más realistas:** vuelve una brisa muy ligera con rachas; grillos con chirridos de varios golpes, armónico y volumen variable, más grillos lejanos y un trino de fondo; ladridos con formantes, temblor y ritmo irregular.
32. **Pantalla de entrada:** al abrir el juego aparece primero una pantalla con la ilustración de la portada arriba y abajo solo el título y el botón «Iniciar» (`#splash`, `.sgo`). Al pulsarlo se funde y deja ver la portada con la lista de historias, y ese toque arranca también el sonido de la noche (los navegadores no dejan arrancar el audio sin un gesto, ni con scroll). Mientras está, la portada queda `inert`. Solo sale al cargar, no al volver de una historia.
33. **Menos grillos:** se quitan los tres grillos cercanos de la portada; quedan dos lejanos y el trino continuo de fondo.
34. **Botón «atrás» del móvil:** dentro de una historia vuelve a la portada en vez de cerrar la página. Al entrar en una historia se añade una entrada al historial con `history.pushState({cc:1},'')` (sin cambiar la URL) y `popstate` cierra los diálogos y llama a `showHome()`; el botón Inicio consume esa entrada con `history.back()` (con `showHome()` de respaldo a los 400 ms).
35. **Pantalla de entrada sin transparencias:** el panel de abajo de `#splash` es opaco desde el primer instante (solo aparecen poco a poco el título y el botón) y `#splash` va en el HTML antes que `#home`, así la lista de historias no se intuye al abrir.
36. **Altavoz en la portada:** botón redondo arriba a la izquierda de la ilustración (`#hsnd`) para activar o quitar el sonido; hace lo mismo que el botón Sonido de la barra (misma preferencia `faro-sonido`) y su icono muestra ondas o una cruz.
37. **Aviso de versión nueva:** la app instalada podía abrir una copia vieja. Ahora, a los 4 s de abrir y cada vez que vuelves a la app (como mucho cada 2 minutos), se descarga la página con `fetch(..., {cache:'reload'})` y se compara su firma (`<meta name="cc-version">` y el texto de los scripts `#cc-main` y `#cc-app`) con la cargada; si cambia, sale en la portada el botón «Hay una versión nueva · Actualizar» (`#hupd`), que recarga. **Al cambiar solo HTML o CSS sin tocar los scripts, hay que subir `cc-version`.**
38. **Repaso de textos de las siete historias:** ortografía, sintaxis y coherencia. Se corrigen escenas cuyo texto se calculaba una sola vez al cargar y no reflejaba el estado (`volver`, `tumbona2` y `rezar` de Valdeluz, `vigia` de El Faro, `sendero`, `celso_cafe` y `remedios_aparece2` de la boda y `rambla_sur_t` de Tabernas; ahora son funciones), opciones que contradecían su resultado («Dejarle ahí» en la pelea de El Faro, «Pedirle que toque la campana» al cura) y textos que daban por hecho objetos que quizá no llevas (el libro de registro en La verdad, las pruebas del final bueno de Tabernas, el medallón en El ojo cerrado). Coherencia: el peldaño roto de El Faro es un tablón de madera en una escalera de piedra; las fechas de la carta de 1974 (escrita en septiembre, «ven antes de San Juan» del año siguiente) y el tío Paco, hermano del abuelo Ramiro, en la boda; Vicente no nació en 1974; el mus se gana «al juego» con as y tres reyes; la tripulación de Minos son cuatro; el télex de Bastiani se envió antes de que nadie supiera del robo; el trato de usted entre Lola y Sotelo; leísmos y pequeños errores de concordancia. El final de Tabernas «Setenta mil pesetas» pasa a llamarse «El soborno» (sale también si aceptas las cincuenta mil).

## Pendiente o ideas



- Activar GitHub Pages. Hace falta para poder instalar el juego, porque dentro del artifact no se puede.
- Ampliar El Faro (plan aprobado): de 60 a unas 130 escenas en tres actos (naufragio, misterio de los raqueros y la muerte de Tomás, encender el faro), lugares nuevos (aldea con embarcadero, capilla y cementerio, sala de guardia, galería exterior), más conversación con Marta, un antagonista, unos 7 finales y unas 45 decisiones. Ilustraciones más detalladas (texturas y niebla con filtros SVG, cielo en capas, olas y árboles animados, personajes con expresiones, primeros planos de objetos). Hecho: 130 escenas, 9 finales, 40 decisiones, mapa.
- Las historias futuras pueden variar en estilo visual y género, relacionadas o no; lo único común es la mecánica de las 4 opciones. El motor no debe asumir nada de una historia concreta.
- Valdeluz: posible segunda entrega (más escenas con Rosalía y Sor Inés despierta, el pueblo, el arriero).
- Próximas historias aprobadas (14 dic 2026): ciencia ficción (hecha: Bajo el hielo de Europa), comedia de enredo (hecha: ¡Que vivan los novios!) y western (hecha: La paga de Tabernas). Hechas las cuatro, cada una con su commit. Después, terror cósmico lovecraftiano como aventura gráfica (hecha: La estrella de Valdecielo).
- Ilustraciones más detalladas (14 dic 2026): una entrega por historia. Hechas El Faro, Valdeluz, la Gran Vía, Europa, la boda, Tabernas y Valdecielo: terminado.
- Valorar un service worker (archivo aparte) para jugar sin conexión.
