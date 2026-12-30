# Arcade

Arcade serveix per jugar amb un comandament als teus jocs de màquines recreatives, consoles de 8 i 16 bits, portàtils i consoles amb disc. És opcional: es marca a l'assistent i es pot desinstal·lar. Home no porta jocs ni BIOS, ni diu on aconseguir-los: posa-hi només els teus.

## Quins sistemes funcionen

Només hi entren els sistemes que funcionen **sense estrebades** en aquesta pantalla: a la seva velocitat durant mitja hora seguida, sense salts d'imatge, sense espetecs al so i sense escalfar-se més del compte. Per això uns sistemes hi són i d'altres no.

| Sistema | Fitxers que valen | BIOS |
| --- | --- | --- |
| Màquines recreatives (anys 80 i 90) | `.zip`, `.7z` (alguns jocs porten a més un `.chd`) | Algunes plaques la necessiten, amb el seu nom: per exemple `neogeo.zip` |
| Consola amb CD (1994) | `.chd` (el millor), `.cue` amb el seu `.bin`, `.pbp`, `.iso`, `.m3u` | Opcional: sense ella funciona gairebé tot |
| Portàtil de 8 bits i la seva versió en color | `.gb`, `.gbc` | Opcional: només dona l'animació d'arrencada |
| Portàtil de 32 bits (2001) | `.gba` | Opcional: molt pocs jocs la necessiten |
| Portàtil en color (1990) | `.gg` | No cal |
| Consola de sobretaula de 8 bits (1983 i 1985) | `.nes`, `.sms` | No cal |
| Consola de targetes (1987) | `.pce` | No cal |
| Consola de sobretaula de 16 bits (1988 i 1990) | `.md`, `.gen`, `.bin`, `.sfc`, `.smc` | No cal |

Els de consola també poden anar dins d'un `.zip`. La portàtil de discos del 2004 i la de dues pantalles només surten si en aquesta pantalla han passat la prova de funcionar sense estrebades.

**El que no funciona**: les consoles de 64 i 128 bits ni la consola del 2000 amb DVD. Necessiten un processador diverses vegades més potent que el d'aquesta pantalla, i l'únic emulador que mou la del 2000 a Android no és lliure. Si puges un disc seu, Arcade el reconeix i t'ho diu; no el desa.

Alguns jocs solts d'un sistema que sí que funciona, com les màquines recreatives en 3D de finals dels 90, són massa pesants: surten a **Per revisar** amb «Aquest joc és massa pesant per a l'Askey» i no s'obren, per no fer una mala partida.

## Pujar els teus jocs

- **Des del [Panell web](panel-web.md)**, al mòbil o a l'ordinador: secció **Jocs**. Arrossega els fitxers; Arcade reconeix de quin sistema és cadascun.
- **A mà**: copia els fitxers a la carpeta `Arcade` de la pantalla (amb `adb push` o un explorador de fitxers).

Arcade ho col·loca tot sol: una carpeta per sistema i, a dins, una per joc. El que no reconeix es queda on és i surt a **Per revisar** amb el motiu. Mai esborra res que no sigui seu.

Alguns casos que Arcade resol tot sol:

- **Diversos discs d'un joc** (`(Disc 1)`, `(Disc 2)`): els ajunta a la seva carpeta i crea la llista de discs. A la pausa surt **Canviar disc**, i el progrés és el mateix per a tots.
- **Un `.bin` sense el seu `.cue`**: si el disc té una sola pista, Arcade crea el `.cue`. Si en té diverses, demana que pugis el `.cue` amb el mateix nom, i s'ajunta sol.
- **Màquines recreatives d'una altra versió**: els conjunts han de ser de la versió que fan servir els emuladors d'Arcade (FinalBurn Neo, i MAME 2003-Plus, que és la 0.78 amb els seus afegits). Es recomanen els conjunts complets, en què cada `.zip` porta tot el que li cal. Si a un li falten fitxers, Arcade diu quants.
- **Una variant sense el seu joc original**: si l'original ja és en un altre joc, **Completar** li copia el que li falta.

## Jugar

Amb el comandament: tria el sistema, tria el joc i prem **A**. **Continuar jugant**, a dalt, obre l'últim joc on el vas deixar.

Amb el dit: el primer toc tria el joc i n'ensenya la fitxa, i el segon l'obre. Dins del joc, el gest de tornar obre la pausa.

El **botó central** del comandament (el del logotip) és la tecla d'Arcade. Premut sol, obre la pausa: continuar, desar, carregar, canviar disc, reiniciar i sortir, i a **Aquest joc**, els ajustos només d'aquest joc. Mantingut amb un altre botó, fa una drecera sense obrir la pausa:

| Drecera | Què fa |
| --- | --- |
| Central + A | Desar a la ranura ràpida |
| Central + B | Carregar la ranura ràpida |
| Central + ← → | Canviar la ranura ràpida (1 a 4) |
| Central + R (mantenir) | Avançament ràpid |
| Central + L (mantenir) | Rebobinar, si està activat |
| Central + Select | Canviar de disc o de vista |
| Central + Y | Captura, a la carpeta del joc |
| Central + Start | Sortir del joc, desant abans |

En un comandament sense botó central, **Select** fa de tecla d'Arcade: **Select + Start** obre la pausa. Si el joc et demana Select, és a la pausa: **Prémer Select**, o **Tirar una moneda** a les màquines recreatives.

## Comandaments

A Arcade, **Comandaments i ajustos → Comandaments i dreceres → Connectar un comandament**: posa el comandament en mode d'emparellament i tria'l, sense sortir d'Arcade. Funcionen els comandaments Bluetooth habituals. El primer que es connecta és el jugador 1, i qui entra a mitja partida, el següent lliure. L'ordre es canvia a la mateixa pantalla.

Sense comandament? Serveix el mòbil: obre-hi el **Panell web**, entra a **Jocs** i toca **Obrir el comandament**. Cada mòbil que es connecti és un jugador més, fins a quatre. Va millor amb el mòbil apaïsat.

En connectar un comandament, l'inici avisa **Comandament connectat · Obrir Arcade**. Mai obre Arcade sola, i l'avís s'apaga a **Comandaments i ajustos → Comandaments i dreceres** o al Panell web.

## Les teves partides

Tot el d'un joc és a la seva carpeta, dins d'`Arcade`:

- `Guardado`: el que desa el mateix joc al seu menú. S'escriu tan bon punt el joc desa, així que un tall de llum no ho perd.
- `Ranuras`: les quatre ranures de la pausa i l'automàtica, que es desa en sortir i cada 5 minuts. Carregar una ranura no toca el que va desar el joc.

Les partides fan servir el format de libretro: valen en altres emuladors de l'ordinador o del mòbil. Una partida d'un altre emulador (`.sav` o `.srm`) amb el nom d'un joc que tens es posa sola al seu `Guardado`; si ja hi havia progrés, Arcade pregunta abans de sobreescriure'l. Copia la carpeta d'un joc i t'emportes el joc amb les seves partides.

Al **Panell web → Jocs** pots descarregar una còpia de les partides, d'un joc o de tots, i tornar-la quan vulguis. Arcade desa al costat el que hi havia.

Si s'actualitza un emulador, alguna ranura feta amb la versió anterior pot no obrir-se: Arcade t'ho diu. El que desa el mateix joc no té aquest problema.

## BIOS

Les BIOS van a la carpeta `BIOS` del seu sistema. Arcade comprova que sigui una que coneix i et diu per a què serveix. En la majoria dels sistemes són opcionals: l'emulador en porta una de pròpia. A **Comandaments i ajustos → Jocs → BIOS i emuladors** es veu què té cada sistema.

## Emuladors

Arcade fa servir emuladors coneguts, compilats pel projecte libretro i sense canvis. Gairebé tots són programari lliure. Alguns (els de màquines recreatives i els de 16 bits) són **no comercials**: es poden fer servir gratis, però la seva llicència no permet vendre'ls, així que no són programari lliure. Tots venen dins d'Arcade: no cal baixar res. A **Comandaments i ajustos → Emuladors** es veu cadascun amb la seva llicència, i a la pausa, a **Aquest joc**, els seus ajustos.

## La teva privadesa

- Arcade no es connecta a Internet: ni assoliments, ni comptes, ni baixades.
- La llista dels teus jocs només la veuen la pantalla i els aparells que vas enllaçar amb el Panell web.
- Mentre jugues, la paraula d'activació de Veu s'atura i torna en sortir.

## Treure Arcade

Es desinstal·la com qualsevol app, i cap actualització la torna a posar. **Els teus jocs i les teves partides no s'esborren**: continuen a la carpeta `Arcade`, i si la tornes a instal·lar hi apareix tot. Per esborrar-los de debò, abans de treure-la fes servir **Esborrar-ho tot d'Arcade** al Panell web, o esborra la carpeta `Arcade`.
