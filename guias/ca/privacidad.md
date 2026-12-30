# La teva privadesa

Home no porta apps de l'operador ni res que enviï les teves dades a ningú. Aquí tens com controlar el micròfon i la càmera, i tot el que pot sortir de la pantalla: cap a on i quan.

## Micròfon i càmera

Es trien a l'assistent, a **La teva privadesa**. Per canviar-ho després:

- El micròfon, amb **Micròfon** al menú de dalt del launcher o al centre de control, a la configuració ràpida d'Android o al [Panell web](panel-web.md).
- Tots dos, a la configuració ràpida d'Android, al Panell web, a **Configura Home → Privadesa** o a **Configuració → Seguretat i privadesa → Controls de privadesa**: **Accés al micròfon** i **Accés a la càmera**.

![A l'inici, de dalt surt el menú de Home: Wi-Fi, Bluetooth, micròfon, No molestis i més](../imagenes/capturas/ca/menu-de-arriba.webp)

Amb l'accés desactivat, cap app no els pot fer servir, encara que tingui permís.

Mentre una app fa servir el micròfon o la càmera, el menú de dalt del launcher diu quina app és. Android ensenyaria a més un punt de color en una cantonada; Home el porta tret, perquè amb «Oye, Home» activat hi seria sempre.

## El que surt de la pantalla

| Què | Cap a on | Quan |
| --- | --- | --- |
| Cercar actualitzacions | Al servidor de Home | Quan cerca, segons la cerca automàtica, o quan toques **Cerca ara** |
| Baixar una versió de Home | Al servidor de Home, que la compta i t'envia a GitHub, d'on es baixa | Només quan la baixes |
| Posar al dia les apps de Home | Igual que una versió de Home | Soles després de cada cerca, si **Actualitza-les soles** està activat, com ve de sèrie |
| Avís de versió nova al faldó | Al servidor de Home | Amb el faldó encès; ve activat i s'apaga a Ambiente |
| Ajuda a millorar Home | Al servidor de Home | Un cop al dia i després de cada actualització, de forma anònima; ve activat i el pots desactivar |
| Explicar un problema | Al servidor de Home | Quan toques **Enviar** i, mentre l'informe continuï obert, cada 6 hores per veure si hi ha resposta |
| El temps i la cerca de ciutats | Open-Meteo | Amb Ambiente, quan tries la teva ciutat i quan preguntes el temps a Veu |
| El radar de pluja | RainViewer | Amb l'avís de pluja activat |
| Els avions | adsb.lol, adsb.fi, adsbdb.com i planespotters.net | Amb l'avís d'avions activat |
| Les notícies | Els mitjans que triïs | Amb els titulars o el butlletí activats |
| Els fons i el mapa | GitHub, on es publica Home | Els fons, un cop, quan es baixa el paquet; del mapa, només els trossos de la teva zona |
| Les veus i el reconeixement de Veu | Al servidor de Home | Quan es baixen, si fas servir Veu |
| Snapcast i droidVNC-NG | GitHub, on els publica el seu autor | Quan els encens a Extres |

A aquests serveis només els arriba el que necessiten: la ciutat o la zona que mires, mai qui ets. Cap no demana compte ni clau.

## El que es queda a casa

- **Projectar** va per la xarxa de casa o directament d'un aparell a l'altre. El que envies no passa per Internet, tret dels vídeos que envies des del reproductor d'un iPhone, un iPad o un Mac: aquests els baixa la pantalla pel seu compte.
- **Monitor** no fa servir Internet: el que mostra no surt de la pantalla.
- El **tauler de Home Assistant** només parla amb el teu Home Assistant. Fully Kiosk es baixa del seu web un sol cop, quan s'instal·la.

## En cercar actualitzacions

Cada vegada que cerca, la pantalla diu quina versió de Home té. Amb «Ajuda a millorar Home» activat, a més es compta un cop al dia, per saber quantes pantalles hi ha a cada versió. No porta res que la identifiqui, ni res teu, i l'adreça IP no es desa.

Tota la resta d'[«Ajuda a millorar Home»](busqueda-y-ayudar.md) és opcional: ve activada i la pots desactivar quan vulguis.
