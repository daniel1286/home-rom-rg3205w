# Panell web

Amb el panell web veus com està la pantalla i en canvies els ajustos des del navegador del mòbil o de l'ordinador, sense tocar-la. Només funciona dins de casa i ve apagat: només el té qui el tria.

## Encendre'l

- **A l'assistent**, encén **Panell web** a **Extres**. Queda instal·lat i encès.
- **Si has actualitzat des de la 2.0**, s'ofereix a les novetats, a **Panell web**, amb el botó **Encén**: et porta a **Extres** i allà l'encens.
- **Si no el vas marcar**, posa'l des d'**Actualitzacions → Les meves apps de Home → Tretes**, amb **Instal·la**. Es posa apagat.
- **Si ja el tens**, obre l'app **Panell web** i activa **Encès**, a dalt a la dreta.

Mentre està encès hi ha un avís fix, «Panell web encès», amb el botó **Apagar**.

## Emparellar el mòbil o l'ordinador

1. A la pantalla, obre l'app **Panell web**. A **Obrir el panell** surten l'adreça i un codi QR.
2. Escaneja el codi amb el mòbil, o escriu l'adreça tal com surt, amb el `:8443` del final. Si l'escrius sense `https://`, la pantalla et porta sola a la versió segura.
3. La primera vegada, el navegador avisa que el certificat no és d'una autoritat coneguda. És normal: és d'aquesta pantalla. Comprova que la seva empremta (SHA-256) és la de l'app: surt a **Obrir el panell**, en tocar **Més detalls**. Al navegador la veus si toques l'avís o el cadenat que hi ha al costat de l'adreça i obres els detalls del certificat. Si coincideix, continua.
4. A **Emparella aquest navegador**, toca **Demanar el codi**. A la pantalla surt el codi de 6 xifres; val 2 minuts.
5. Escriu-lo a **Codi de la pantalla**. Si vols, posa un nom a l'aparell, per reconèixer-lo després a la llista.
6. Toca **Emparellar**.

Ja ets al panell. Les vegades següents aquest navegador hi entra directament, sense codi.

> [!TIP]
> Si a la pantalla surt un codi que no has demanat, toca **Tancar** i aquest codi deixa de valer. Algú de la teva xarxa, també el mòbil d'un convidat connectat a la teva Wi-Fi, està intentant emparellar un navegador.

## Què s'hi pot fer

| Part | Què hi ha |
| --- | --- |
| Ara | Què es veu a la pantalla i si va bé o hi ha alguna cosa per mirar. Amb un toc: la pantalla, **Llar de foc**, **No molestis**, **Micròfon**, **Projectar** i **Despertador**. També la brillantor, el volum i la música que sona |
| Pantalla | Com la vols veure: Android, Home o Cupertino. Amb Cupertino, l'**Esfera**; amb Home, quines peces surten. I el que es veu en repòs: la ciutat del temps, la nit i la brillantor, la pluja i els vols i **Festes i aniversaris**. El fons i les notícies surten amb Android i amb Home; el rellotge i el disseny, només amb Android. A més, **Lletra** i **Despertador** |
| Veu i so | Qui et contesta, la paraula d'activació, els idiomes de Veu, el volum de les alarmes i **Altaveu per al teu mòbil** |
| Projectar | Encendre'l o apagar-lo, qui pot enviar, tallar el que es rep i **Enviar al televisor** |
| Jocs | Amb [Arcade](arcade.md) a la pantalla: pujar jocs, obrir-los allà, desar una còpia de les partides o tornar-la, les col·leccions i esborrar |
| Versions | Si Home està al dia, baixar i instal·lar la versió nova i cada quan cerca sola. I les **Apps de Home**, cadascuna amb el seu estat, per posar-la, treure-la, aturar-la o reiniciar-la |
| Sistema | Com va per dins, el **Registre d'Android**, sense dades personals, **Idioma, hora i nom**, **Privadesa**, qui entra al panell, els darrers canvis i **Reiniciar…**, amb dues confirmacions al navegador i un compte enrere de 15 segons a la pantalla, amb **Cancel·lar** |
| Ajuda | Amb el botó de dalt: el **Manual de Home**, el mateix de l'app Ajuda, per cercar-hi i llegir-lo en l'idioma de la pàgina. Amb l'app Ajuda a la pantalla, també **Explicar un problema** i **Els meus informes** |

El que no es pot fer mai des del panell: canviar la Wi-Fi o la seva contrasenya, la depuració ADB, el root o els certificats; posar o treure apps que no siguin de Home; fer servir la càmera o escoltar pel micròfon.

## Explicar un problema des del navegador

A **Ajuda → Explicar un problema** expliques un error sense anar a la pantalla. No l'envia el navegador: l'envia l'app Ajuda de la pantalla, igual que si l'expliquessis allà, i queda a la seva llista **Els meus informes**.

1. A **De què és?**, tria la part de Home que falla.
2. A **Què passa**, explica què feies, què esperaves i què ha passat.
3. Si vols, marca **Adjuntar el registre del sistema**.
4. Toca **Revisar**. A **Així s’envia** veus exactament el que sortirà de la pantalla, ja sense correus, adreces web, IP, MAC, noms de la xarxa de casa ni claus d'accés.
5. Toca **Enviar**. Et dona un codi, com ara `H-7K3Q2M`. La resposta surt a **Els meus informes**, aquí i a l'app Ajuda.

> [!NOTE]
> Sense l'app Ajuda a la pantalla, aquesta part no surt; el manual, sí. Més a [Explicar un problema](contar-un-problema.md).

## Segur dins de casa

- Només escolta a la Wi-Fi de casa i rebutja el que no en vingui. No obre res al router ni passa per cap núvol.
- Tot va xifrat (HTTPS), amb un certificat propi d'aquesta pantalla. La seva clau es desa al magatzem de claus d'Android i no en surt mai.
- Cada canvi surt un moment a la pantalla i queda apuntat a **Últims canvis**, amb l'aparell que l'ha fet.
- Un navegador que no es fa servir en 90 dies s'ha de tornar a emparellar.

## Si no et deixa emparellar

| El que passa | Què has de fer |
| --- | --- |
| No surt el codi a la pantalla | Obre l'app **Panell web** a la pantalla i toca **Emparellar**: surt el codi que està en ús o un de nou |
| «Aquest no és el codi. Queden … intents.» | Mira bé el codi de la pantalla i torna'l a escriure |
| «El codi ha caducat. Demana'n un altre.» | Han passat els 2 minuts: torna a tocar **Demanar el codi** |
| «Massa intents amb aquest codi. Demana'n un altre.» | Demana un codi nou |
| «Des d'aquest aparell ja no queden intents amb aquest codi…» | Cada aparell té 2 intents per codi. Espera que caduqui, al cap de 2 minuts, i demana'n un altre |
| «S'han fallat diversos codis seguits…» | Obre l'app **Panell web** a la pantalla i toca **Emparellar** |
| «Espera … segons abans de demanar un altre codi.» | Espera el que diu i torna'l a demanar |
| «Ja hi ha 12 aparells emparellats. Treu-ne algun des de la pantalla.» | A l'app, a **Aparells emparellats**, treu-ne algun que ja no facis servir |

## Treure un aparell o apagar el panell

- **A la pantalla**, a l'app **Panell web**: a **Aparells emparellats**, toca **Treure** en un o, si n'hi ha més d'un, **Treure'ls tots**.
- **Al navegador**: a **Sistema → Qui entra en aquest panell**, toca **Treure** al que vulguis, o a baix **Desemparellar aquest navegador**. Aquest navegador torna a demanar el codi.
- **Apagar-lo**: toca **Apagar** a l'avís o desactiva **Encès** a l'app. Apagat, no hi ha res escoltant.
- Si creus que algú té una còpia del certificat, a l'app, a **Obrir el panell → Més detalls**, toca **Fer un certificat nou** i confirma-ho amb **Fer-ne un de nou**. L'empremta canvia i cada navegador avisarà un cop més.

## Treure'l o tornar-lo a posar

El panell web es desinstal·la com qualsevol app, i es torna a posar des d'**Actualitzacions → Les meves apps de Home → Tretes**. Ho tens a [Treure o tornar a posar apps](quitar-o-poner-apps.md).

- En tornar-lo a posar s'instal·la apagat: obre l'app i activa **Encès**.
- La pantalla fa un altre certificat: cada navegador avisarà un cop més i caldrà tornar-los a emparellar.
- En canvi, en actualitzar el panell el certificat no canvia i els navegadors continuen entrant sense codi.
