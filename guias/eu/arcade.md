# Arcade

Arcade aplikazioa aginte batekin jolasteko da: arcade makinetako jokoak, 8 eta 16 biteko kontsoletakoak, eramangarrietakoak eta diskodun kontsoletakoak. Aukerakoa da: laguntzailean markatzen da, eta desinstala daiteke. Home-k ez dakar ez jokorik ez BIOSik, eta ez du esaten non lortu: jarri zureak bakarrik.

## Zer sistemak dabiltzan

Pantaila honetan **etenik gabe** dabiltzan sistemak bakarrik sartzen dira: beren abiaduran ordu erdiz jarraian, irudi-jauzirik gabe, soinuan kraskadarik gabe eta gehiegi berotu gabe. Horregatik daude sistema batzuk eta beste batzuk ez.

| Sistema | Balio duten fitxategiak | BIOSa |
| --- | --- | --- |
| Arcade makinak (80ko eta 90eko hamarkadak) | `.zip`, `.7z` (joko batzuek `.chd` bat ere badute) | Plaka batzuek behar dute, bere izenarekin: adibidez `neogeo.zip` |
| CDdun kontsola (1994) | `.chd` (onena), `.cue` bere `.bin`-arekin, `.pbp`, `.iso`, `.m3u` | Aukerakoa: hura gabe ia dena dabil |
| 8 biteko eramangarria eta bere koloretako bertsioa | `.gb`, `.gbc` | Aukerakoa: abioko animazioa bakarrik ematen du |
| 32 biteko eramangarria (2001) | `.gba` | Aukerakoa: oso joko gutxik behar dute |
| Koloretako eramangarria (1990) | `.gg` | Ez da behar |
| 8 biteko mahai-kontsola (1983 eta 1985) | `.nes`, `.sms` | Ez da behar |
| Txartel-kontsola (1987) | `.pce` | Ez da behar |
| 16 biteko mahai-kontsola (1988 eta 1990) | `.md`, `.gen`, `.bin`, `.sfc`, `.smc` | Ez da behar |

Kontsoletakoak `.zip` baten barruan ere joan daitezke. 2004ko disko eramangarria eta bi pantailakoa pantaila honetan etenik gabe ibiltzeko proba gainditu badute bakarrik agertzen dira.

**Dabiltzanak ez direnak**: 64 eta 128 biteko kontsolak, eta DVDdun 2000ko kontsola. Pantaila honetakoa baino hainbat aldiz indartsuagoa den prozesadore bat behar dute, eta Androiden 2000koa mugitzen duen emuladore bakarra ez da librea. Haien disko bat igotzen baduzu, Arcadek ezagutu eta esan egiten dizu; ez du gordetzen.

Dabilen sistema bateko joko solte batzuk, 90eko hamarkadaren amaierako 3Dko arcade jokoak adibidez, astunegiak dira: **Berrikusteko** atalean agertzen dira «Joko hau astunegia da Askeyrentzat» oharrarekin, eta ez dira irekitzen, partida txarrik ez emateko.

## Igo zure jokoak

- **[Web panelatik](panel-web.md)**, mugikorrean edo ordenagailuan: **Jokoak** atala. Arrastatu fitxategiak; Arcadek ezagutzen du bakoitza zer sistematakoa den.
- **Eskuz**: kopiatu fitxategiak pantailaren `Arcade` karpetara (`adb push` erabilita edo fitxategi-arakatzaile batekin).

Arcadek bere kasa kokatzen ditu: karpeta bat sistema bakoitzeko eta, barruan, bat joko bakoitzeko. Ezagutzen ez duena dagoen lekuan geratzen da, eta **Berrikusteko** atalean agertzen da arrazoiarekin. Ez du inoiz ezabatzen berea ez den ezer.

Arcadek bere kasa konpontzen dituen kasu batzuk:

- **Joko bateko hainbat disko** (`(Disc 1)`, `(Disc 2)`): bere karpetan biltzen ditu eta disko-zerrenda sortzen du. Etenaldian **Aldatu diskoa** agertzen da, eta aurrerapena bera da guztientzat.
- **`.bin` bat bere `.cue` gabe**: diskoak pista bakarra badu, Arcadek `.cue` sortzen du. Hainbat baditu, izen bereko `.cue` igotzeko eskatzen du, eta bere kasa elkartzen da.
- **Beste bertsio bateko arcade jokoak**: multzoek Arcaderen emuladoreek erabiltzen duten bertsiokoak izan behar dute (FinalBurn Neo, eta MAME 2003-Plus, hau da, 0.78 bertsioa bere gehigarriekin). Multzo osoak gomendatzen dira, `.zip` bakoitzak bere guztia daramatenak. Bati fitxategiak falta bazaizkio, Arcadek esaten du zenbat.
- **Aldaera bat bere jatorrizko jokorik gabe**: jatorrizkoa beste joko batean badago, **Osatu** sakatuta falta zaiona kopiatzen zaio.

## Jolastu

Aginteaz: aukeratu sistema, aukeratu jokoa eta sakatu **A**. Goian, **Jarraitu jokatzen** sakatuta azken jokoa irekitzen da utzi zenuen lekuan.

Hatzarekin: lehen ukituak jokoa aukeratu eta bere fitxa erakusten du, eta bigarrenak ireki egiten du. Jokoaren barruan, atzera egiteko keinuak etenaldia irekitzen du.

Aginteko **erdiko botoia** (logoa duena) Arcaderen tekla da. Bakarrik sakatuta, etenaldia irekitzen du: jarraitu, gorde, kargatu, diskoa aldatu, berrabiarazi eta irten, eta **Joko hau** atalean, joko horren ezarpenak bakarrik. Beste botoi batekin batera sakatuta edukiz gero, lasterbide bat egiten du etenaldia ireki gabe:

| Lasterbidea | Zer egiten du |
| --- | --- |
| Erdikoa + A | Gorde zirrikitu azkarrean |
| Erdikoa + B | Kargatu zirrikitu azkarra |
| Erdikoa + ← → | Aldatu zirrikitu azkarra (1etik 4ra) |
| Erdikoa + R (sakatuta eduki) | Aurrera azkar |
| Erdikoa + L (sakatuta eduki) | Atzera eraman, piztuta badago |
| Erdikoa + Select | Aldatu diskoa edo ikuspegia |
| Erdikoa + Y | Pantaila-argazkia, jokoaren karpetara |
| Erdikoa + Start | Irten jokotik, aurretik gordeta |

Erdiko botoirik gabeko aginte batean, **Select** da Arcaderen tekla: **Select + Start** sakatuta etenaldia irekitzen da. Jokoak berak Select eskatzen badu, etenaldian dago: **Select sakatu**, edo **Txanpona sartu** arcade makinetan.

## Aginteak

Arcaden, **Aginteak eta ezarpenak → Aginteak eta lasterbideak → Konektatu aginte bat**: jarri agintea parekatze moduan eta aukeratu, Arcadetik irten gabe. Ohiko Bluetooth aginteek funtzionatzen dute. Lehenengo konektatzen dena 1. jokalaria da, eta erdian sartzen dena, hurrengo librea. Ordena pantaila berean aldatzen da.

Aginterik ez? Mugikorrak balio du: ireki bertan **Web panela**, sartu **Jokoak** atalean eta ukitu **Ireki agintea**. Konektatzen den mugikor bakoitza jokalari bat gehiago da, gehienez lau. Hobeto dabil mugikorra etzanda.

Aginte bat konektatzean, hasierak **Agintea konektatuta · Ireki Arcade** oharra ematen du. Ez du inoiz Arcade bere kabuz irekitzen, eta oharra **Aginteak eta ezarpenak → Aginteak eta lasterbideak** atalean edo Web panelean itzaltzen da.

## Zure partidak

Joko baten gauza guztiak bere karpetan daude, `Arcade` barruan:

- `Guardado`: jokoak berak bere menuan gordetzen duena. Jokoak gordetzen duen unean idazten da, beraz, argia joaten bada ez da galtzen.
- `Ranuras`: etenaldiko lau zirrikituak eta automatikoa, irtetean eta 5 minuturo gordetzen dena. Zirrikitu bat kargatzeak ez du ukitzen jokoak gordetakoa.

Partidak libretro formatuan daude: ordenagailuko edo mugikorreko beste emuladore batzuetan balio dute. Beste emuladore bateko partida bat (`.sav` edo `.srm`), duzun joko baten izenarekin, bere kasa jartzen da bere `Guardado` karpetan; lehendik aurrerapenik bazegoen, Arcadek galdetu egiten du gainidatzi aurretik. Kopiatu joko baten karpeta, eta jokoa bere partidekin eramango duzu.

**Web panela → Jokoak** atalean partiden kopia bat deskarga dezakezu, joko batena edo guztiena, eta nahi duzunean itzuli. Arcadek ondoan gordetzen du lehen zegoena.

Emuladore bat eguneratzen bada, aurreko bertsioarekin egindako zirrikituren bat ez da agian irekiko: Arcadek esaten du. Jokoak berak gordetzen duenak ez du arazo hori.

## BIOSa

BIOSak bere sistemaren `BIOS` karpetan doaz. Arcadek egiaztatzen du ezagutzen duen bat dela, eta zertarako den esaten dizu. Sistema gehienetan aukerakoak dira: emuladoreak berea dakar. **Aginteak eta ezarpenak → Jokoak → BIOSak eta emuladoreak** atalean ikusten da sistema bakoitzak zer duen.

## Emuladoreak

Arcadek emuladore ezagunak erabiltzen ditu, libretro proiektuak konpilatuak eta aldaketarik gabe. Ia denak software librea dira. Batzuk (arcade makinetakoak eta 16 bitekoak) **ez-komertzialak** dira: doan erabil daitezke, baina beren lizentziak ez du uzten saltzen, beraz, ez dira software librea. Denak Arcaderen barruan datoz: ez dago ezer deskargatu beharrik. **Aginteak eta ezarpenak → Emuladoreak** atalean bakoitza bere lizentziarekin ikusten da, eta etenaldian, **Joko hau** atalean, bere ezarpenak.

## Zure pribatutasuna

- Arcade ez da Internetera konektatzen: ez lorpenik, ez konturik, ez deskargarik.
- Zure jokoen zerrenda pantailak eta Web panelarekin lotu dituzun gailuek bakarrik ikusten dute.
- Jolasten ari zaren bitartean, Ahotsa aplikazioaren aktibatzeko hitza gelditu egiten da, eta irtetean itzultzen da.

## Kendu Arcade

Beste edozein aplikazio bezala desinstalatzen da, eta ez du inongo eguneratzek berriro jartzen. **Zure jokoak eta partidak ez dira ezabatzen**: `Arcade` karpetan jarraitzen dute, eta berriro instalatzen baduzu, dena agertzen da. Benetan ezabatzeko, kendu aurretik erabili **Ezabatu Arcadeko guztia** Web panelean, edo ezabatu `Arcade` karpeta.
