# Home Assistant panela

Pantailak zure Home Assistant panela pantaila osoan erakuts dezake, eta pizten den bakoitzean bere kasa ireki. Fully Kioskek egiten du, eta laguntzaileak instalatzen du **Home Assistant panela** pizten baduzu.

## Nola geratzen den konfiguratuta

Laguntzailean:

1. **Gehigarriak** atalean, ireki **Aukera gehiago** eta piztu **Home Assistant panela**, **Aplikazio gehiago** atalean.
2. **Non dago zure Home Assistant?** galderan, ukitu **Konektatu** aurkitu duenaren ondoan, edo idatzi zurearen helbidea, adibidez `homeassistant.local:8123`.

Aplikatzean, laguntzaileak Fully Kiosk deskargatzen du bere webgunetik, benetakoa dela egiaztatzen du, zure Home Assistanten helbidea jartzen dio eta hasierako pantaila gisa uzten du. Amaitzean, zure panela agertzen da.

## Zure Home Assistantek https eta ziurtagiri propioa erabiltzen baditu

Gehitu ziurtagiria laguntzailean, **Gehigarriak → Aukera gehiago → Adituentzat → Ziurtagiri propioak** atalean (.crt edo .pem fitxategi bat), panelak onar dezan. [IP finkoa, MAC helbidea eta ziurtagiriak](red-y-certificados.md) gidan duzu.

## Helbidea aldatu

Helbidea Fully Kiosken ezarpenetan aldatzen da: pasatu hatza ezkerreko ertzetik haren menua irekitzeko, sartu haren ezarpenetan eta aldatu hasierako orria (**Start URL**).

Fullyren aukera batzuk ordainpekoak dira; panela erakusteko ez dira behar.

## Ambientearekin

Panelarekin Home-ren Ambientea agertzea nahi baduzu:

- Fullyn, itzali pantaila piztuta mantentzeko haren aukera (**Keep Screen On**). Bestela, Ambientea ez da inoiz agertuko.
- Ez erabili Fullyren pantaila-babeslea aldi berean.

Gehiago [Ambientea](salvapantallas.md) gidan.

## Betiko hasierara itzuli

Panela erabiltzeari uzten badiozu, aldatu hasierako pantaila: pasatu hatza goitik behera, ireki **Ezarpenak** gurpilarekin, eta joan **Aplikazioak → Aplikazio lehenetsiak → Hasierako aplikazioa** atalera. Aukeratu lehen zenuen hasierako pantaila; **Trebuchet** Androidena da. Edo errazago: **Konfiguratu Home → Gehigarriak → Aplikazio gehiago** atalean, itzali **Home Assistant panela**. Panela kentzen da, eta zure hasiera itzultzen da.
