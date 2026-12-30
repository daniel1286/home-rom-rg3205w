# Arcade

Arcade é para xogar cun mando aos teus xogos de máquinas recreativas, consolas de 8 e 16 bits, portátiles e consolas con disco. É opcional: márcase no asistente e pódese desinstalar. Home non trae xogos nin BIOS, nin di onde conseguilos: pon só os teus.

## Que sistemas van

Só entran os sistemas que van **sen tiróns** nesta pantalla: á súa velocidade durante media hora seguida, sen saltos de imaxe, sen estalos no son e sen quentarse de máis. Por iso uns sistemas están e outros non.

| Sistema | Ficheiros que valen | BIOS |
| --- | --- | --- |
| Máquinas recreativas (anos 80 e 90) | `.zip`, `.7z` (algúns xogos levan ademais un `.chd`) | Algunhas placas necesítana, co seu nome: por exemplo `neogeo.zip` |
| Consola con CD (1994) | `.chd` (o mellor), `.cue` co seu `.bin`, `.pbp`, `.iso`, `.m3u` | Opcional: sen ela vai case todo |
| Portátil de 8 bits e a súa versión en cor | `.gb`, `.gbc` | Opcional: só dá a animación de arranque |
| Portátil de 32 bits (2001) | `.gba` | Opcional: moi poucos xogos a necesitan |
| Portátil en cor (1990) | `.gg` | Non fai falta |
| Consola de sobremesa de 8 bits (1983 e 1985) | `.nes`, `.sms` | Non fai falta |
| Consola de tarxetas (1987) | `.pce` | Non fai falta |
| Consola de sobremesa de 16 bits (1988 e 1990) | `.md`, `.gen`, `.bin`, `.sfc`, `.smc` | Non fai falta |

Os de consola tamén poden ir dentro dun `.zip`. A portátil de discos de 2004 e a de dúas pantallas só saen se nesta pantalla pasaron a proba de ir sen tiróns.

**O que non vai**: as consolas de 64 e 128 bits nin a consola de 2000 con DVD. Necesitan un procesador varias veces máis potente que o desta pantalla, e o único emulador que move a de 2000 en Android non é libre. Se subes un disco seu, Arcade recoñéceo e dío; non o garda.

Algúns xogos soltos dun sistema que si vai, como as recreativas en 3D de finais dos 90, son demasiado pesados: saen en **Por revisar** con «Este xogo é demasiado pesado para a Askey» e non se abren, para non dar unha mala partida.

## Subir os teus xogos

- **Desde o [Panel web](panel-web.md)**, no móbil ou no ordenador: sección **Xogos**. Arrastra os ficheiros; Arcade recoñece de que sistema é cada un.
- **A man**: copia os ficheiros ao cartafol `Arcade` da pantalla (con `adb push` ou cun explorador de ficheiros).

Arcade colócao só: un cartafol por sistema e, dentro, un por xogo. O que non recoñece quédase onde está e sae en **Por revisar** co motivo. Nunca borra nada que non sexa seu.

Algúns casos que Arcade resolve só:

- **Varios discos dun xogo** (`(Disc 1)`, `(Disc 2)`): xúntaos no seu cartafol e crea a lista de discos. Na pausa sae **Cambiar disco**, e o progreso é o mesmo para todos.
- **Un `.bin` sen o seu `.cue`**: se o disco ten unha soa pista, Arcade crea o `.cue`. Se ten varias, pide que subas o `.cue` co mesmo nome, e xúntase só.
- **Recreativas doutra versión**: os conxuntos teñen que ser da versión que usan os emuladores de Arcade (FinalBurn Neo, e MAME 2003-Plus, que é a 0.78 cos seus engadidos). Recoméndanse os conxuntos completos, nos que cada `.zip` leva todo o seu. Se a un lle faltan ficheiros, Arcade di cantos.
- **Unha variante sen o seu xogo orixinal**: se o orixinal xa está noutro xogo, **Completar** cópialle o que lle falta.

## Xogar

Co mando: escolle o sistema, escolle o xogo e preme **A**. **Seguir xogando**, arriba, abre o último xogo onde o deixaches.

Co dedo: o primeiro toque escolle o xogo e amosa a súa ficha, e o segundo ábreo. Dentro do xogo, o xesto de volver abre a pausa.

O **botón central** do mando (o do logo) é a tecla de Arcade. Premido só, abre a pausa: seguir, gardar, cargar, cambiar disco, reiniciar e saír, e en **Este xogo**, os axustes só dese xogo. Mantido con outro botón, fai un atallo sen abrir a pausa:

| Atallo | Que fai |
| --- | --- |
| Central + A | Gardar na rañura rápida |
| Central + B | Cargar a rañura rápida |
| Central + ← → | Cambiar a rañura rápida (1 a 4) |
| Central + R (manter) | Avance rápido |
| Central + L (manter) | Rebobinar, se está acendido |
| Central + Select | Cambiar de disco ou de vista |
| Central + Y | Captura, ao cartafol do xogo |
| Central + Start | Saír do xogo, gardando antes |

Nun mando sen botón central, **Select** fai de tecla de Arcade: **Select + Start** abre a pausa. Se o xogo che pide Select, está na pausa: **Premer Select**, ou **Botar unha moeda** nas recreativas.

## Mandos

En Arcade, **Mandos e axustes → Mandos e atallos → Conectar un mando**: pon o mando en modo de emparellar e escólleo, sen saír de Arcade. Van os mandos Bluetooth habituais. O primeiro que se conecta é o xogador 1, e quen entra a metade, o seguinte libre. A orde cámbiase na mesma pantalla.

Sen mando? Vale o móbil: abre nel o **Panel web**, entra en **Xogos** e toca **Abrir o mando**. Cada móbil que se conecte é un xogador máis, ata catro. Vai mellor co móbil deitado.

Ao conectar un mando, o inicio avisa **Mando conectado · Abrir Arcade**. Nunca abre Arcade soa, e o aviso apágase en **Mandos e axustes → Mandos e atallos** ou no Panel web.

## As túas partidas

Todo o dun xogo está no seu cartafol, dentro de `Arcade`:

- `Guardado`: o que garda o propio xogo no seu menú. Escríbese en canto o xogo garda, así que un corte de luz non o perde.
- `Ranuras`: as catro rañuras da pausa e a automática, que se garda ao saír e cada 5 minutos. Cargar unha rañura non toca o que gardou o xogo.

As partidas van no formato de libretro: valen noutros emuladores do ordenador ou do móbil. Unha partida doutro emulador (`.sav` ou `.srm`) co nome dun xogo que tes ponse soa no seu `Guardado`; se xa había progreso, Arcade pregunta antes de sobrescribilo. Copia o cartafol dun xogo e lévaste o xogo coas súas partidas.

En **Panel web → Xogos** podes descargar unha copia das partidas, dun xogo ou de todos, e devolvela cando queiras. Arcade garda ao lado o que había.

Se se actualiza un emulador, algunha rañura feita coa versión anterior pode non abrirse: Arcade dío. O que garda o propio xogo non ten ese problema.

## BIOS

As BIOS van no cartafol `BIOS` do seu sistema. Arcade comproba que sexa unha que coñece e dite para que serve. Na maioría dos sistemas son opcionais: o emulador leva unha propia. En **Mandos e axustes → Xogos → BIOS e emuladores** vese que ten cada sistema.

## Emuladores

Arcade usa emuladores coñecidos, compilados polo proxecto libretro e sen cambios. Case todos son software libre. Algúns (os de recreativas e os de 16 bits) son **non comerciais**: pódense usar de balde, pero a súa licenza non deixa vendelos, así que non son software libre. Todos veñen dentro de Arcade: non hai que descargar nada. En **Mandos e axustes → Emuladores** vese cada un coa súa licenza, e na pausa, en **Este xogo**, os seus axustes.

## A túa privacidade

- Arcade non se conecta a Internet: nin logros, nin contas, nin descargas.
- A lista dos teus xogos só a ven a pantalla e os aparellos que ligaches co Panel web.
- Mentres xogas, a palabra de activación de Voz detense e volve ao saír.

## Quitar Arcade

Desinstálase coma calquera app, e ningunha actualización a volve poñer. **Os teus xogos e as túas partidas non se borran**: seguen no cartafol `Arcade`, e se a volves instalar aparece todo. Para borralos de verdade, antes de quitala usa **Borrar todo o de Arcade** no Panel web, ou borra o cartafol `Arcade`.
