# Home-ren hasiera

Launcher moduan, hasierako pantaila Home-rena da, bere bi gaietako batekin: **Home**, ordu handiarekin eta zure piezekin, edo **Cupertino**, bere txartelekin eta bere esferekin. Hemen duzu bakoitza nola erabiltzen den eta modua nola aldatzen den. Lehen aldian, gida labur batek keinuak erakusten ditu.

## Pantaila modua aukeratu

Pantaila hiru eratara erabil daiteke:

| Modua | Nolakoa den |
| --- | --- |
| **Android** (modu arrunta) | LineageOS-en hasiera, Home-ren itxurarekin, tableta bat bezala. Inork erabiltzen ez duenean, Ambientea ager daiteke |
| **Home** (launcher modua) | Ordu handia, eguraldia eta albisteak; aplikazioak, tiradera batean. Inork erabiltzen ez duenean, berdin jarraitzen du |
| **Cupertino** (launcher modua) | Ordua, eguraldia, egutegia eta etxea txarteletan. Inork erabiltzen ez duenean, esfera bat agertzen da pantaila osoan |

![Pantaila erabiltzeko hiru moduak: Android, Home eta Cupertino](../imagenes/capturas/eu/modo-de-pantalla.webp)

Laguntzailean aukeratzen da, eta **Pantaila modua** aukeran aldatzen da. Hor argia edo iluna, letra eta hizkuntza ere aukeratzen dituzu. Ukitzen duzuna berehala jartzen da, eta desegin daiteke. Aukera hori hemen dago:

- Launcherrean, goiko menuan (Home) edo kontrol-zentroan (Cupertino).
- Androidekin, ezarpen bizkorretan: pasatu hatza behera goi-goitik.
- [Web panelean](panel-web.md), **Pantaila** atalean.

Home Assistant panela instalatuta badago, hura da hasierako pantaila. Hemen aukeratzen duzuna gordeta geratzen da hura kentzen duzunerako.

## Home gaia

Ordu handia zure atzealdearen gainean, argazki edo bideo bat, aukeratzen dituzun piezak inguruan eta zure aplikazioetarako lasterbide-errenkada bat.

![Home-ren hasiera, keinuen barra txikia behean duela](../imagenes/capturas/eu/inicio.webp)

| Zertarako | Egin hau |
| --- | --- |
| Aplikazio guztiak ikusi | Pasatu hatza gora. **Aplikazioak** irekitzen da, goian **Bilatu aplikazio bat** duela. Ixteko, pasatu behera edo sakatu kanpoan |
| Informazio-panela ikusi | Pasatu hatza ezkerrera: **Eguraldia**, **Euri-radarra**, **Hurrengoak**, **Egitekoak**, **Gaur**, **Abisuak**, **Entzuten ari dena**, **Home** (zer esanik dagoenean bakarrik: bertsio berri bat dagoela, mikrofonoa itzalita dagoela, nork proiektatzen duen edo sarerik ez dagoela), **Etxea** eta **Titularrak**. **Editatu pantaila hau** aukeran erabakitzen duzu zer txartel agertzen diren eta zer ordenatan. Itzultzeko, pasatu eskuinera |
| Aplikazio interesgarriak ikusi | Pasatu hatza eskuinera. Itzultzeko, pasatu ezkerrera |
| Goiko menua ireki | Pasatu hatza behera |

![Pasatu hatza ezkerrera hasieran, eta informazio-panela agertzen da](../imagenes/capturas/eu/panel-de-informacion.webp)

![Pasatu hatza eskuinera hasieran, eta aplikazio interesgarriak agertzen dira](../imagenes/capturas/eu/apps-interesantes.webp)

Ukitu gabe 30 segundo igarotakoan, irekita duzuna ixten da, eta pantaila hasierara itzultzen da: ordua, atzealdea, piezak eta zure lasterbideak. Lehen ukituak esnatu besterik ez du egiten, ezer ireki gabe.

> [!NOTE]
> Hasiera ikusten den bitartean, goitik hatza pasatzeak Home-ren menua irekitzen du, ez Androiden jakinarazpenak. Beste edozein aplikaziotan, goiko barrak betiko moduan funtzionatzen du.

### Piezak

| Pieza | Zer erakusten du |
| --- | --- |
| Eguraldia eta data | Zure hiriko eguraldia eta eguna. Data ukituz gero, egutegia irekitzen da |
| Alarma | Hurrengo alarma |
| Abisua | Iristen den azken abisua |
| Behealdeko zerrenda | Banda bat, eguraldiarekin, titularrekin eta abisuekin |
| Atzerako kontua | Iratzargailuak jo arte falta dena |
| Euria laster | Hurrengo orduan euria egingo duen |
| Musika | Jotzen ari dena, jotzen ari den bitartean |

Berez, data eguraldiarekin eta behealdeko zerrenda agertzen dira.

Aldatzeko, eduki sakatuta pieza bat edo ukitu **Editatu hasiera** goiko menuan. Arrastatu mugitzeko, egin atximur edo erabili heldulekua tamaina aldatzeko, eta ukitu × kentzeko. **Gehitu** aukerarekin beste bat jartzen duzu, **Berrezarri** aukerarekin (baten bat mugitu baduzu agertzen da) beren tokira eta tamainara itzultzen dira, eta **Desegin** aukerarekin hasieran zegoen bezala geratzen da. Amaitzean, ukitu **Eginda**; ukitu gabe irteten bazara ere, gorde egiten da. Ordua eta musika ezin dira kendu.

Behealdeko zerrendaren gainean bost lasterbide arteko errenkada bat dago, ohiko aplikazioak tiradera atera gabe irekitzeko. Berez, Home-ren lehen aplikazioak agertzen dira. Era berean aldatzen dira, hasiera editatzean: kendu lasterbide bat bere ×-arekin edo gehitu beste bat +-arekin, eta ukitu **Eginda**.

Zer pieza agertzen diren Ambientea aplikazioan ere aukeratzen da, **Pantaila → Home-ren hasiera** atalean.

### Goiko menua

Pasatu hatza behera hasieran:

- **Wi-Fi** eta **Bluetootha** ukitu batekin pizten eta itzaltzen dira. Eduki sakatuta **Aukeratu sarea** edo **Aukeratu gailua** egiteko; Cupertinorekin, geziarekin ere bai.
- **Mikrofonoa**, **Ez molestatu**, **Proiektatu** eta **Tximinia**, ukitu batekin.
- **Pantaila modua**, Androidera edo Cupertinora pasatzeko.
- **Abisuak** aukerak Androiden jakinarazpenak irekitzen ditu, eta **Android ezarpenak** aukerak, haren ezarpenak.
- Distira eta bolumena, beren barrekin.
- **Editatu hasiera** eta **Konfiguratu Home**.
- Web panela eta Monitor, badituzu, abiarazteko edo gelditzeko.
- **Itzali** eta **Berrabiarazi**; egin aurretik galdetzen dute.
- Bertsio berri bat badago, **Home … hemen da**, **Instalatu** botoiarekin.
- Aplikazio batek mikrofonoa edo kamera erabiltzen badu, zein den.

![Hasieran, goitik Home-ren menua ateratzen da: Wi-Fi, Bluetooth, mikrofonoa, Ez molestatu eta gehiago](../imagenes/capturas/eu/menu-de-arriba.webp)

## Cupertino gaia

Ordua, eguraldia, egutegia eta etxea lau txarteletan eta, azpian, zure aplikazioen barra bat. Inork erabiltzen ez duenean, esfera bat agertzen da pantaila osoan. Aplikazio bereizia da, Cupertino hasiera, eta gaia aukeratzean bere kabuz jartzen da.

### Txartelak

| Txartela | Zer erakusten du | Ukitzean |
| --- | --- | --- |
| Ordua | Ordua eta data, egunarekin aldatzen den kolorezko hondo baten gainean | Erlojua irekitzen da, zure alarmekin |
| Eguraldia | Zure hiriko eguraldia, bere zeruarekin | Bere esfera irekitzen da |
| Egutegia | Hilabetea eta datorrena | Egun batek bere esfera irekitzen du; hitzordu batek, bere xehetasunak |
| Etxea | Zure argiak eta Home Assistanteko gailuak | Botoi bakoitzak berea pizten edo itzaltzen du; ate bat edo garajea irekitzeko, beste ukitu bat eskatzen du, eta mugitzen ari dela, ukitu batek gelditzen du |

![Cupertino gaia: ordua, eguraldia, egutegia eta etxea txarteletan, eta aplikazioen barra](../imagenes/capturas/eu/cupertino-inicio.webp)

Musika jotzen ari bada, haren txartela ere agertzen da. Ukitzean pantaila osoan irekitzen da, azalarekin, bolumenarekin eta **Aurrekoa**, **Pausatu** edo **Jarraitu** eta **Hurrengoa** botoiekin. Inork pantaila erabiltzen ez badu, bere kabuz irekitzen da.

Beheko barran sei aplikazio sartzen dira eta, amaieran, **Aplikazioak** botoia, guztiekin. Berez lehenengoak agertzen dira; beste batzuk aukeratzeko, eduki sakatuta barra.

| Zertarako | Egin hau |
| --- | --- |
| Aplikazio guztiak ikusi | Pasatu hatza gora, edo ukitu **Aplikazioak** |
| Kontrol-zentroa ireki | Pasatu hatza behera edozein lekutatik, edo ukitu goiko eskuineko marratxoa |
| Esferak ikusi | Pasatu hatza ezkerrera; eskuinera, itzuli egiten zara |
| Zer txartel, esfera eta barrako aplikazio agertzen diren eta zer ordenatan erabaki | Eduki sakatuta txartel bat (Etxearena izan ezik), esfera bat edo barra, edo ukitu **Editatu pantailak** kontrol-zentroan |

### Esferak

Inork erabiltzen ez duenean, pantailak esfera bat erakusten du, eta lehen ukituak esnatu besterik ez du egiten. Pasatu hatza ezkerrera hurrengora joateko. Eskuinera pasatuz, etorritako bidetik itzultzen zara, txarteletaraino; esfera edo beheko etxetxoa ukituz gero, zuzenean itzultzen zara. **Ordua** eta **Erlojua** esferetan, ordua ukitzen baduzu zure alarmak irekitzen dira.

![Cupertinoren esfera bat: inork pantaila erabiltzen ez duenean agertzen da](../imagenes/capturas/eu/cupertino-esfera.webp)

| Esfera | Zer erakusten du |
| --- | --- |
| Argazkiak | Uneko atzealdea, Home gaiaren bideo edo argazki bera, ordu erraldoia gainean duela. Berez datorrena da |
| Piezak | Lauzak, data, erlojua, eguraldia, datorrena eta jotzen ari dena erakusten dituztenak |
| Ordua | Ordua bakarrik, erraldoia, eta data |
| Erlojua | Orratzdun erloju bat |
| Egutegia | Hilabete osoa, gaurko eguna markatuta eta datorrena |
| Eguraldia | Oraingo tenperatura eta hurrengo orduak, zure hirian. Hiririk gabe, non aukeratzen den esaten du |
| Etxea | Zure argiak eta Home Assistanteko gailuak, ukitu batekin erabiltzeko. **Konfiguratu Home** aplikazioan konektatzen da |
| Katua | Home-ren katua, ordu eta eguraldi bakoitzean dagokiona egiten, ordua eta data ondoan |
| Maskota | Home-ren maskota bere mahaian, gauez lo hartzen duena, orduarekin eta datarekin |

Ikusgai utzi zenuen azkena geratzen da. Web panelean ere aukeratzen da, **Pantaila → Esfera** atalean.

### Kontrol-zentroa

Pasatu hatza behera edozein lekutatik. Home gaiaren goiko menuak duen gauza bera du, lauzetan, eta bi gehiago: **Atsedena**, esferara berehala pasatzen dena, eta **Editatu pantailak**. Azpian distira eta bolumena daude eta, behe-behean, **Itzali** eta **Berrabiarazi**. Gainerakoa, hala nola Web panela, Monitor edo musika, lauzak gora pasatzean agertzen da. Kanpoan ukituta edo atzera eginez ixten da.

![Kontrol-zentroa, bere lauzekin, distira eta bolumena](../imagenes/capturas/eu/centro-de-control.webp)

## Jaiak eta urtebetetzeak

San Valentinen, Inauterietan, Pazkoan, San Joanetan, Halloweenen, Gabonetan, Urte Berrian, Erregeetan eta zuk gehitutako urtebetetze eta jaietan, Home-ren hasiera eta Ambientea jaiez janzten dira: jaiaren atzealdea, banda bere kolore eta zorionekin, girlanda bat goian eta geruza animatu bat (bihotzak, konfetia, petaloak, txingarrak, saguzarrak, malutak, izarrak, globoak…). Cupertinorekin, atzealdea, girlanda eta geruza **Argazkiak** esferan agertzen dira. Geruzak pantaila ahultzean ere jarraitzen du.

Datak eta urtebetetzeak Ambientea aplikazioan aldatzen dira, **Atzealdea → Editatu jaiak** atalean, edo Web panelean. Jai bakoitza desaktiba daiteke. [Ambientea](salvapantallas.md) gidan duzu.
