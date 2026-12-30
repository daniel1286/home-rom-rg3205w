# IP finkoa, MAC helbidea eta ziurtagiriak

Sare eta zerbitzari propioetarako aukerak. Behar dituzun ez badakizu, ez dituzu behar: berez datorrenarekin, dena dabil.

## IP finkoa

Normalean, bideratzaileak ematen dio pantailari bere IP helbidea. Beti bera izatea nahi baduzu, adibidez ADB bidez edo Home Assistantetik sartzeko:

- **Laguntzailean**, Wi-Fiaren galderan, ireki **Aukera gehiago → IP finkoa** eta aktibatu **Erabili IP finkoa**: IPa, atebidea eta DNSa. Lehenik, Wi-Fi sarera konektatu behar da. Gero, era berean aldatzen da **Konfiguratu Home → Wifia eta izena** aukeran.
- **Gero**, **Ezarpenak → Sareak eta Internet → Internet** atalean, ukitu zure sarearen gurpila, gero arkatza, eta **Aukera aurreratuak → IP ezarpenak** atalean aukeratu **Estatikoa**.

Beste modu bat, pantaila ukitu gabe: erreserbatu IPa zure bideratzailean, pantailaren MAC helbidearentzat.

## MAC helbidea

Bideratzaileak pantaila ezagutzeko erabiltzen duen zenbakia da. Laguntzailean, Wi-Fiaren galderan, ireki **Aukera gehiago → MAC helbidea**:

| Aukera | Zer egiten duen |
| --- | --- |
| Fabrikakoa mantendu | Gailuaren betikoa. Hori da berez datorrena |
| Berri bat sortu | Ausazko bat, zure sarerako finkoa: bideratzaileak pantaila berri bat ikusten du |

Azpian **Gailu honen MACa** dago, gailu osoarena aldatzen duena: **Sortu MAC berri bat** edo **Itzuli hasierakora**. Berrabiaraztean aplikatzen da. Erabili bideratzaileak arazoak ematen badizkizu bakarrik.

Gero, zure sarearen ezarpenetan aldatzen da, **Pribatutasuna** atalean: **Erabili ausaz aukeratutako MAC helbidea** edo **Erabili gailuaren MAC helbidea**.

## Ziurtagiri propioak

Etxeko zerbitzariek https eta ziurtagiri propioa erabiltzen badituzte, pantailak ezagutu egin behar du haietaz fidatzeko.

- **Laguntzailean**, **Gehigarriak** atalean, ireki **Aukera gehiago** eta, **Adituentzat** atalean, **Ziurtagiri propioak**. Ukitu **Gehitu ziurtagiria (.crt edo .pem)** eta aukeratu fitxategia. Gero, era berean aldatzen da **Konfiguratu Home → Gehigarriak** aukeran.
- **Gero**, **Ezarpenak → Segurtasuna eta pribatutasuna → Segurtasun-ezarpen gehiago → Enkriptatzea eta kredentzialak → Instalatu ziurtagiri bat → CA ziurtagiria** atalean.

Erabiltzailearen biltegian geratzen dira. Kentzeko, **Enkriptatzea eta kredentzialak → Kredentzial fidagarriak** atalean, **Erabiltzailea** fitxan.
