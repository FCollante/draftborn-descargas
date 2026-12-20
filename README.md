<p align="center">
  <img src="docs/banner.png" alt="Draftborn: la partida se gana en la selección de campeón" width="100%">
</p>

<p align="center">
  <a href="https://github.com/FCollante/draftborn-descargas/releases/latest/download/Draftborn-Windows.exe"><img src="docs/btn-win.png" alt="Descargar Draftborn para Windows" height="76"></a>
</p>

<p align="center">
  <a href="https://github.com/FCollante/draftborn-descargas/releases/latest"><img src="https://img.shields.io/github/v/release/FCollante/draftborn-descargas?label=versi%C3%B3n&color=b6ff3b&labelColor=0a0b0d&style=flat-square" alt="Versión"></a>
  <img src="https://img.shields.io/badge/precio-gratis-b6ff3b?labelColor=0a0b0d&style=flat-square" alt="Gratis">
  <img src="https://img.shields.io/badge/pesa-3%20MB-b6ff3b?labelColor=0a0b0d&style=flat-square" alt="Pesa 3 MB">
  <img src="https://img.shields.io/badge/se%20actualiza-sola-b6ff3b?labelColor=0a0b0d&style=flat-square" alt="Se actualiza sola">
</p>

<br>

<p align="center">
  <img src="docs/shot-seleccion.png" alt="Draftborn durante la selección de campeón: la build de Ahri contra Zed, tu equipo a la izquierda y los rivales a la derecha" width="100%">
</p>

**Draftborn** es una app para League of Legends que mira tu selección de campeón y te ayuda a ganarla: qué pickear, con qué build y runas, qué le falta a tu equipo y cómo jugar contra tu rival. Los datos salen de partidas de Maestro para arriba de 13 regiones, del parche actual, no de opiniones.

Es liviana (3 MB, casi nada de memoria mientras esperas partida) y vive en la bandeja de Windows: cuando entras a la selección, la ventana aparece sola.

## Qué hace

- **El draft en vivo.** Tu equipo a la izquierda con sus roles, los rivales a la derecha y tu campeón al medio. Se va llenando a medida que cada uno elige.
- **Picks, counters y bans.** Varias opciones según lo que le falta a tu equipo y contra quién te toca, con su porcentaje de victorias en high elo.
- **Build y runas contra esos rivales.** Ítems, runas, orden de habilidades y hechizos, corregidos según el daño del equipo rival. Al fijar tu campeón te pregunta si te los carga en el cliente; en Ajustes eliges si pregunta, los carga solos o solo con el botón *Cargar runas e ítems*.
- **Cómo jugar el cruce.** Oro, experiencia y súbditos al minuto 15 contra tu rival, en qué fase de la partida gana tu campeón, tres consejos contra cada campeón y cómo lo arman los profesionales.
- **Jungla.** La limpieza de tu campeón en video y el recorrido en el mapa en el mismo orden del video, según tu lado, más por dónde empiezan los de high elo. Con Ivern, el orden en que marca los campamentos.
- **El parche, los campeones y los ítems.** Qué cambió en el parche, más fuerte o más débil, la ficha de cada campeón con sus habilidades en video, y cada ítem con lo que da y cuándo conviene armarlo.
- **Un Inicio con tu campeón.** Tus campeones de más maestría en grande, con sus skins, y al bajar tu cuenta y el parche.
- **En la partida (opcional).** Una ventana chica encima del juego con tu build según lo que compran los rivales, qué habilidad subir, tu primer recorrido de jungla y consejos contra tu rival. Aparece mientras aprietas Tab, junto al marcador del juego (o siempre, si lo prefieres). Viene apagada: en Ajustes la activas y eliges qué muestra, su tamaño y su fondo.
- **Se actualiza con un clic.** Cuando hay una versión nueva, Ajustes te lo dice y la instala.

Cubre la Grieta del Invocador (clasificatorias, normales y Clash). En ARAM, Arena y los demás modos te dice que no lo cubre, en vez de mostrar recomendaciones que no sirven ahí.

<table>
  <tr>
    <td width="50%"><img src="docs/shot-inicio.png" alt="El Inicio de Draftborn con Ahri en grande"></td>
    <td width="50%"><img src="docs/shot-runas.png" alt="Al fijar Ahri, Draftborn pregunta si carga sus runas y su build"></td>
  </tr>
  <tr>
    <td align="center"><sub>El Inicio, con tu campeón en grande</sub></td>
    <td align="center"><sub>Al fijar tu campeón, te carga runas e ítems si quieres</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/shot-jungla.png" alt="La pantalla de Jungla: el recorrido del video en el mapa"></td>
    <td width="50%"><img src="docs/shot-items.png" alt="La vista de Ítems: qué da el Filo del Infinito y cuándo armarlo"></td>
  </tr>
  <tr>
    <td align="center"><sub>El recorrido en el mismo orden que el video</sub></td>
    <td align="center"><sub>Cada ítem: qué da y cuándo armarlo</sub></td>
  </tr>
</table>

## Los datos de partidas son para un grupo

Draftborn usa una clave personal de Riot, que solo sirve para un grupo chico y privado. Si estás en el grupo, la app te reconoce sola al abrir el cliente de League; si no, necesitas un código de invitación, que se pega en Ajustes. Sin eso la app igual funciona, pero sin builds ni números de high elo.

## No arriesga tu cuenta

Draftborn mira el juego **solo desde afuera**, con lo que el propio Riot deja abierto:

- al cliente de LoL solo le **pregunta** cómo va la selección; nunca acepta partidas, ni pickea, ni banea, ni cambia hechizos por ti;
- la única vez que **escribe** algo es al cargar runas e ítems (cuando aprietas el botón o, si lo eliges en Ajustes, al fijar tu campeón): crea una página de runas y un set de ítems propios de Draftborn, igual que las apps conocidas de builds;
- dentro de la partida solo lee la API en vivo que abre el propio juego, y su ventana es una ventana aparte, transparente, que deja pasar los clics y no tapa minimapa, marcador, tienda ni habilidades;
- no lee ni escribe la memoria del juego, no se inyecta y no manda teclas ni clics; para mostrarse con Tab solo pregunta si la tecla está apretada, sin quitársela al juego;
- no sigue cooldowns, ultis ni hechizos rivales, y no tiene timers de jungla.

No hay que crear cuenta y no muestra nombres de otros jugadores.

## Instalar

1. Baja **[Draftborn-Windows.exe](https://github.com/FCollante/draftborn-descargas/releases/latest/download/Draftborn-Windows.exe)** y ábrelo.
2. Si aparece **"Windows protegió su PC"**, toca **Más información → Ejecutar de todas formas**. Sale porque el instalador todavía no tiene una firma comprada; no es un virus.
3. Aprieta **Instalar**. En unos segundos queda listo y se abre.

Desde ahí parte sola con Windows, escondida en la bandeja, hasta que entres a una selección.

<table>
  <tr>
    <td width="50%"><img src="docs/shot-ajustes.png" alt="Ajustes de Draftborn"></td>
    <td width="50%"><img src="docs/shot-actualizar.png" alt="Aviso de versión nueva en Ajustes"></td>
  </tr>
  <tr>
    <td align="center"><sub>Ajustes por secciones, con la ventana de la partida a la vista</sub></td>
    <td align="center"><sub>Cuando hay una versión nueva, se instala con un clic</sub></td>
  </tr>
</table>

### Actualizaciones

Cada versión viene firmada: la app comprueba la firma antes de instalarla, así que solo acepta versiones publicadas aquí. Lo que trae cada una está en [Releases](https://github.com/FCollante/draftborn-descargas/releases).

<details>
<summary><b>English</b></summary>

Draftborn is a League of Legends app that watches your champion select and helps you win it, based on Master+ games from 13 regions on the current patch:

- the live draft, with picks, counters and bans for what your team is missing;
- builds, runes, skill order and spells adjusted to the enemy team's damage; when you lock in it offers to load them into the client (or does it on its own, or only with the button: your choice in Settings);
- how to play your matchup: gold, XP and CS at 15, when your champion wins, three tips against every champion and how pros build it;
- jungle: your champion's clear on video and the route in the same order as the video, for your side of the map;
- the patch changes, every champion's abilities, and every item with when to build it;
- an optional small window over the game with your build, which ability to level, your first jungle route and tips against your opponent. It shows while you hold Tab (or always); turn it on in Settings.

Match data is for a small private group (Riot personal key): members are recognized automatically when the client opens; others need an invite code.

It only reads what Riot's client and the game's own live API expose. The single write is loading runes and items, which creates a Draftborn rune page and item set. To show on Tab it only asks whether the key is down, without taking it from the game. It never touches game memory, never injects or sends input, never tracks enemy cooldowns and has no jungle timers.

**Windows:** download [Draftborn-Windows.exe](https://github.com/FCollante/draftborn-descargas/releases/latest/download/Draftborn-Windows.exe). If SmartScreen says "Windows protected your PC", click **More info → Run anyway** (the installer isn't code-signed yet). The app is in Spanish and English (Settings).

</details>

---

<sub>Draftborn no está respaldado por Riot Games y no refleja las opiniones de Riot Games ni de nadie oficialmente involucrado en producir o administrar las propiedades de Riot Games. Riot Games y todas sus propiedades asociadas son marcas comerciales o marcas registradas de Riot Games, Inc.</sub>
