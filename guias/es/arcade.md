# Arcade

Arcade es para jugar con un mando a tus juegos de recreativas, consolas de 8 y 16 bits, portátiles y consolas con disco. Es opcional: se marca en el asistente y se puede desinstalar. Home no trae juegos ni BIOS, ni dice dónde conseguirlos: pon solo los tuyos.

## Qué sistemas van

Solo entran los sistemas que van **sin tirones** en esta pantalla: a su velocidad durante media hora seguida, sin saltos de imagen, sin chasquidos en el sonido y sin calentarse de más. Por eso unos sistemas están y otros no.

| Sistema | Ficheros que valen | BIOS |
| --- | --- | --- |
| Recreativas (años 80 y 90) | `.zip`, `.7z` (algunos juegos llevan además un `.chd`) | Algunas placas la necesitan, con su nombre: por ejemplo `neogeo.zip` |
| Consola con CD (1994) | `.chd` (el mejor), `.cue` con su `.bin`, `.pbp`, `.iso`, `.m3u` | Opcional: sin ella va casi todo |
| Portátil 8 bits y su versión en color | `.gb`, `.gbc` | Opcional: solo da la animación de arranque |
| Portátil 32 bits (2001) | `.gba` | Opcional: muy pocos juegos la necesitan |
| Portátil en color (1990) | `.gg` | No hace falta |
| Sobremesa 8 bits (1983 y 1985) | `.nes`, `.sms` | No hace falta |
| Consola de tarjetas (1987) | `.pce` | No hace falta |
| Sobremesa 16 bits (1988 y 1990) | `.md`, `.gen`, `.bin`, `.sfc`, `.smc` | No hace falta |

Los de consola pueden ir también dentro de un `.zip`. La portátil de discos de 2004 y la de dos pantallas solo salen si en esta pantalla han pasado la prueba de ir sin tirones.

**Lo que no va**: las consolas de 64 y 128 bits ni la consola de 2000 con DVD. Necesitan un procesador varias veces más potente que el de esta pantalla, y el único emulador que mueve la de 2000 en Android no es libre. Si subes un disco suyo, Arcade lo reconoce y te lo dice; no lo guarda.

Algunos juegos sueltos de un sistema que sí va, como las recreativas en 3D de finales de los 90, son demasiado pesados: salen en **Por revisar** con «Este juego es demasiado pesado para la Askey» y no se abren, para no dar una mala partida.

## Subir tus juegos

- **Desde el [Panel web](panel-web.md)**, en el móvil o el ordenador: sección **Juegos**. Arrastra los ficheros; Arcade reconoce de qué sistema es cada uno.
- **A mano**: copia los ficheros a la carpeta `Arcade` de la pantalla (con `adb push` o un explorador de archivos).

Arcade lo coloca solo: una carpeta por sistema y, dentro, una por juego. Lo que no reconoce se queda donde está y sale en **Por revisar** con el motivo. Nunca borra nada que no sea suyo.

Algunos casos que Arcade resuelve solo:

- **Varios discos de un juego** (`(Disc 1)`, `(Disc 2)`): los junta en su carpeta y crea la lista de discos. En la pausa sale **Cambiar disco**, y el progreso es el mismo para todos.
- **Un `.bin` sin su `.cue`**: si el disco tiene una sola pista, Arcade crea el `.cue`. Si tiene varias, pide que subas el `.cue` con el mismo nombre, y se junta solo.
- **Recreativas de otra versión**: los conjuntos tienen que ser de la versión que usan los emuladores de Arcade (FinalBurn Neo, y MAME 2003-Plus, que es la 0.78 con sus añadidos). Se recomiendan los conjuntos completos, en los que cada `.zip` lleva todo lo suyo. Si a uno le faltan ficheros, Arcade dice cuántos.
- **Una variante sin su juego original**: si el original ya está en otro juego, **Completar** le copia lo que le falta.

## Jugar

Con el mando: elige el sistema, elige el juego y pulsa **A**. **Seguir jugando**, arriba, abre el último juego donde lo dejaste.

Con el dedo: el primer toque elige el juego y enseña su ficha, y el segundo lo abre. Dentro del juego, el gesto de volver abre la pausa.

El **botón central** del mando (el del logo) es la tecla de Arcade. Pulsado solo, abre la pausa: seguir, guardar, cargar, cambiar disco, reiniciar y salir, y en **Este juego**, los ajustes de solo ese juego. Mantenido con otro botón, hace un atajo sin abrir la pausa:

| Atajo | Qué hace |
| --- | --- |
| Central + A | Guardar en la ranura rápida |
| Central + B | Cargar la ranura rápida |
| Central + ← → | Cambiar la ranura rápida (1 a 4) |
| Central + R (mantener) | Avance rápido |
| Central + L (mantener) | Rebobinar, si está encendido |
| Central + Select | Cambiar de disco o de vista |
| Central + Y | Captura, a la carpeta del juego |
| Central + Start | Salir del juego, guardando antes |

En un mando sin botón central, **Select** hace de tecla de Arcade: **Select + Start** abre la pausa. Si el juego te pide Select, está en la pausa: **Pulsar Select**, o **Echar una moneda** en las recreativas.

## Mandos

En Arcade, **Mandos y ajustes → Mandos y atajos → Conectar un mando**: pon el mando en modo de emparejar y elígelo, sin salir de Arcade. Van los mandos Bluetooth habituales. El primero que se conecta es el jugador 1, y quien entra a mitad, el siguiente libre. Se cambia el orden en la misma pantalla.

¿Sin mando? Vale el móvil: abre el **Panel web** en él, entra en **Juegos** y toca **Abrir el mando**. Cada móvil que se conecte es un jugador más, hasta cuatro. Va mejor con el móvil tumbado.

Al conectar un mando, el inicio avisa **Mando conectado · Abrir Arcade**. Nunca abre Arcade sola, y el aviso se apaga en **Mandos y ajustes → Mandos y atajos** o en el Panel web.

## Tus partidas

Todo lo de un juego está en su carpeta, dentro de `Arcade`:

- `Guardado`: lo que guarda el propio juego en su menú. Se escribe en cuanto el juego guarda, así que un corte de luz no lo pierde.
- `Ranuras`: las cuatro ranuras de la pausa y la automática, que se guarda al salir y cada 5 minutos. Cargar una ranura no toca lo que guardó el juego.

Las partidas van en el formato de libretro: valen en otros emuladores del ordenador o del móvil. Una partida de otro emulador (`.sav` o `.srm`) con el nombre de un juego que tienes se pone sola en su `Guardado`; si ya había progreso, Arcade pregunta antes de pisarlo. Copia la carpeta de un juego y te llevas el juego con sus partidas.

En el **Panel web → Juegos** puedes descargar una copia de las partidas, de un juego o de todos, y devolverla cuando quieras. Arcade guarda al lado lo que había.

Si se actualiza un emulador, alguna ranura hecha con la versión anterior puede no abrirse: Arcade lo dice. Lo que guarda el propio juego no tiene ese problema.

## BIOS

Las BIOS van en la carpeta `BIOS` de su sistema. Arcade comprueba que sea una que conoce y te dice para qué sirve. En la mayoría de los sistemas son opcionales: el emulador lleva una propia. En **Mandos y ajustes → Juegos → BIOS y emuladores** se ve qué tiene cada sistema.

## Emuladores

Arcade usa emuladores conocidos, compilados por el proyecto libretro y sin cambios. Casi todos son software libre. Algunos (los de recreativas y los de 16 bits) son **no comerciales**: se pueden usar gratis, pero su licencia no deja venderlos, así que no son software libre. Todos vienen dentro de Arcade: no hay que bajar nada. En **Mandos y ajustes → Emuladores** se ve cada uno con su licencia, y en la pausa, en **Este juego**, sus ajustes.

## Tu privacidad

- Arcade no se conecta a internet: ni logros, ni cuentas, ni descargas.
- La lista de tus juegos solo la ven la pantalla y los aparatos que enlazaste con el Panel web.
- Mientras juegas, la palabra de activación de Voz se para y vuelve al salir.

## Quitar Arcade

Se desinstala como cualquier app, y ninguna actualización la vuelve a poner. **Tus juegos y tus partidas no se borran**: siguen en la carpeta `Arcade`, y si vuelves a instalarla aparece todo. Para borrarlos de verdad, antes de quitarla usa **Borrar todo lo de Arcade** en el Panel web, o borra la carpeta `Arcade`.
