# ADB arazketa

ADBri esker, pantaila ordenagailu batetik kudea dezakezu aginduen bidez: aplikazioak instalatu, erregistroa ikusi, fitxategiak kopiatu. Desaktibatuta dator, eta behar duenarentzat bakarrik da.

> [!WARNING]
> ADB aktibatuta, zure sarera sarbidea duen edonor saia daiteke pantaila kontrolatzen. Aktibatu erabiltzen duzun bitartean bakarrik, eta itzali amaitzean.

## Nola aktibatu

### Laguntzailean

**Gehigarriak** atalean, ireki **Aukera gehiago** eta, **Adituentzat** atalean, **Arazketa (ADB)**. Aktibatu **USB bidezko arazketa** eta, kablerik gabe nahi baduzu, **Sare bidezko arazketa**. Azpian konektatzeko helbidea agertzen da, beti 5555 atakarekin. Itzalita dator. Gero, era berean aldatzen da **Konfiguratu Home** aukeran, **Gehigarriak** lerroan.

### Ezarpenetatik

1. **Ezarpenak → Gailuari buruz** atalean, sakatu zazpi aldiz **Konpilazio-zenbakia**. **Garatzaileentzako aukerak** agertzen dira.
2. Sartu **Ezarpenak → Sistema → Garatzaileentzako aukerak** atalean.
3. Aktibatu **USB bidezko arazketa** edo **Hari gabeko arazketa**.

Ordenagailu bat lehen aldiz konektatzen denean, pantailak baimena ematen diozun galdetzen du.

## Sare bidez

Laguntzailean **Sare bidezko arazketa** piztuta badago, pantailak beti entzuten du 5555 atakan, eta horrela jarraitzen du berrabiarazi ondoren ere. Ordenagailuan:

`adb connect <pantailaren IPa>:5555`

Lehen aldian, pantailak galdetzen dizu ordenagailu hori baimentzen duzun. IPa laguntzailean agertzen da, etengailuaren azpian.

Androiden **Hari gabeko arazketa** nahiago baduzu, **Garatzaileentzako aukerak** atalean, kode batekin parekatzen da (`adb pair`), eta haren ataka aktibatzen den bakoitzean aldatzen da.

## Kable bidez

Home instalatzeko erabilitako kable bera behar da: Rev5 ereduan, barneko konektorerako egokigailuarekin. [Instalazio-gidan](../INSTALAR.md#2-saber-si-es-rev4-o-rev5-y-conectarlo-al-pc) duzu.

> [!IMPORTANT]
> Ordenagailuaren USB kablea konektatuta badago, pantaila ez da guztiz abiarazten. Kendu kablea berrabiarazi aurretik.

## Nola itzali

**Konfiguratu Home → Gehigarriak → Adituentzat → Arazketa (ADB)** atalean, itzali **Sare bidezko arazketa** eta **USB bidezko arazketa**. Androidena erabili bazenuen, desaktibatu **Hari gabeko arazketa** ere **Garatzaileentzako aukerak** atalean.
