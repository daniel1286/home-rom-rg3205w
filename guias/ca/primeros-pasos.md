# Primers passos

La primera vegada que s'engega, Home obre un assistent que deixa la pantalla a punt en uns minuts. Fa una pregunta per pantalla, en quatre parts: el bàsic, la teva pantalla, la veu i els extres. Aquí tens què pregunta cadascuna, què et convé triar i on es canvia després.

## Abans de començar

- La pantalla ha d'estar endollada. No té bateria: si la desendolles, s'apaga.
- Tingues a mà la contrasenya de la teva Wi-Fi.
- Si la faràs servir de tauler de Home Assistant o d'altaveu de casa, deixa engegat el teu servidor: l'assistent el busca a la xarxa.

A dalt veus en quina part ets i, a baix, **Enrere** i **Següent**. Amb la Wi-Fi connectada surt també **Fes servir el recomanat**, que et porta al repàs final amb tot triat. El que gairebé ningú no necessita va plegat a **Més opcions**, dins de cada pregunta. Gairebé res no s'aplica fins al final, així que pots anar endavant i enrere sense por.

## El bàsic

**Idioma.** «En quina llengua et parlo?». L'assistent canvia a l'instant i la pantalla es queda en aquest idioma. A **Més opcions**, el fus horari (Península i Balears, Canàries, Ceuta i Melilla o Portugal), si l'hora es pren d'Internet, el format de 24 hores i la teva ciutat, d'on surten el temps, el sol, la pluja i els avions.

**Wi-Fi.** Tria la teva xarxa, escriu la contrasenya i toca **Connecta**. Si no surt, toca **Torna a cercar**. Pots continuar amb **Continua sense Wi-Fi**, però sense connexió no es pot instal·lar el tauler de Home Assistant ni posar l'hora automàtica. A **Més opcions** hi ha el **Nom de la pantalla**: com es dirà a la teva xarxa, per Bluetooth i quan hi projectis. Si en tens més d'una a casa, posa-li el de l'habitació: Menjador, Cuina, Entrada… També hi són la IP fixa i l'adreça MAC, que tenen la seva guia: [IP fixa, MAC i certificats](red-y-certificados.md).

**Cercant actualitzacions.** Amb el Wi-Fi connectat, l'assistent mira si hi ha una versió nova de Home. Si està al dia, ho diu i continua sol. Si n'hi ha una de nova, t'ensenya què porta: **Actualitza ara** la baixa i la instal·la, la pantalla es reinicia sola i l'assistent continua on eres; **Més tard** continua l'assistent i la deixa esperant a Actualitzacions. Sense connexió, continua sol. Les apps de Home es posen al dia soles.

**Lletra.** Petita, Normal o Gran. Ve en Normal. Quan en toques una, tota la pantalla canvia perquè vegis com queda. Val per a totes les apps de Home, Ambiente inclòs. A **Més opcions** es fa més gran també Configuració, el teclat i les apps que instal·lis, per si se't queden petits.

## La teva pantalla

**Com vols veure la pantalla?** Tria'n una de les tres:

| Opció | Com és |
| --- | --- |
| **Android** (mode normal) | L'inici de LineageOS, amb l'aspecte de Home, com una tauleta. Quan ningú no la fa servir, pot sortir Ambiente |
| **Home** (mode launcher) | L'hora gran, el temps i les notícies; les apps, al calaix. Quan ningú no la fa servir, continua igual |
| **Cupertino** (mode launcher) | L'hora, el temps, el calendari i la casa en targetes. Quan ningú no la fa servir, surt una esfera a pantalla completa |

![Les tres maneres de fer servir la pantalla: Android, Home i Cupertino](../imagenes/capturas/ca/modo-de-pantalla.webp)

Home i Cupertino són el launcher de Home, cadascun amb el seu aspecte. Els tens explicats a [L'inici de Home](inicio-de-home.md). Es canvia quan vulguis a **Mode de pantalla**. A **Més opcions** tries com et mous per la pantalla: amb **Botons**, a la vista a baix a les apps (ve així), o amb **Gestos**. Canvia a l'instant. Ho tens explicat a [Moure't per Home](moverte-por-home.md).

A sota, a **Clar o fosc**, tries si es veu **Clar**, **Fosc** o **Automàtic**, que es posa fosc de nit, alhora que la nit d'Ambiente. Cupertino ve en clar i Home, en fosc. Val també per a Configuració i les altres apps.

**Què es veu quan ningú no la fa servir?** El que surt quan fa una estona que ningú no la toca. Quan la toques, torna el de sempre. Les opcions depenen del que vas triar a dalt:

- Amb Android o amb Home: **Hora i temps**, sobre un fons en vídeo; **Hora i temps, en quiet**, sobre una foto que no es mou, que és el que menys gasta; o **Llar de foc**.
- Amb Cupertino: **Les seves esferes**. Es canvien al mateix inici.

A **Més opcions**: amb Android, al cap de quanta estona surt; amb Android o amb Home, **Com es veu**, per triar el fons i el que mostra; **Apagar la pantalla del tot**, si prefereixes que no quedi res encès; **Atenua la pantalla després de** (de sèrie, als 5 minuts sense tocar-la baixa la brillantor; quan la toques, torna) i **Brillantor en atenuar-se**; i **La nit i la brillantor**. Tot això es canvia després a l'app Ambiente, menys apagar la pantalla del tot, que és a **Configura Home → Repòs**.

**Què t'explica Ambiente?** Surt amb Android, si has triat que surti Ambiente. Tries la teva ciutat i si vols avisos de pluja, d'avions, el butlletí de notícies i el despertador. A **Més opcions**, què mostra, les notícies, les notificacions, les festes i les teves línies. Tot es canvia després a l'app Ambiente.

## Veu

**Vols parlar amb la pantalla?** Tria qui et respon. La paraula d'activació se sent a la pantalla, sense Internet.

| Opció | Què fa |
| --- | --- |
| **No** | Sense assistent de veu |
| **Home** | Alarmes, temporitzadors, el temps o obrir una app. Tot a la pantalla, sense Internet. El que dius no es desa ni surt de la pantalla |
| **Una altra app de veu** | Respon l'app d'un altre assistent, si la tens. El que diguis després de la paraula surt de casa. Cal aquesta app amb el teu compte i les **Apps de Google**, a **Extres** |
| **Home Assistant** | Respon el teu Home Assistant, dins de la xarxa de casa |

Amb qualsevol menys **No**, s'instal·la l'app Veu i es baixa l'idioma de la pantalla. A **Més opcions**, la **Paraula d'activació**, per cridar-lo sense tocar res. Ho tens tot a [Veu](voz.md).

## Extres

**Què més vols que faci?** Encén el que faràs servir: el que deixis apagat no s'instal·la ni es queda funcionant.

| Opció | Per a què |
| --- | --- |
| Projectar | El que es veu i sona al teu iPhone, Mac, Windows o Android, en aquesta pantalla. Quan l'encens, a **Rebre de** tries de quins aparells |
| Altaveu per al teu mòbil | La música del mòbil sona aquí per Bluetooth |
| Panell web | Controlar la pantalla des del navegador del mòbil o de l'ordinador, dins de casa |
| Apps de Google (microG) | Per a apps de Google Play com YouTube o Netflix. Fa servir uns 100 MB de memòria mentre funciona |

A **Més opcions**:

- **Més apps**: Monitor, [Arcade](arcade.md), Ajuda, el **Tauler de Home Assistant** (el teu tauler a pantalla completa, que s'obre sol en engegar), l'**Altaveu de casa** (sona alhora que la resta d'altaveus, amb el teu servidor de música), **Gestionar la pantalla des de l’ordinador**, F-Droid, Aurora Store i, si les vols, **Calendari**, **Gravadora**, **Música** i **Galeria**, que es baixen quan les tries.
- **Qui hi pot enviar** a Projectar. **Amb codi la primera vegada** (ve així): els aparells d'Apple escriuen un codi de quatre xifres que surt a la pantalla, i els altres hi demanen permís. **Qualsevol de casa**: qualsevol aparell de la teva xarxa hi envia sense preguntar. **Amb contrasenya**: els aparells d'Apple fan servir una contrasenya que tries tu.
- **Per a experts**: certificats propis, depuració (ADB) i root. Els tens explicats a la secció [Avançat](README.md#avançat).

Amb Home o Cupertino, després surt **La casa a l’inici**: connecta el teu Home Assistant per veure i controlar els teus llums i aparells. I el que encenguis i necessiti alguna cosa més t'ho pregunta també: on és el teu Home Assistant (el busca a la teva xarxa; si no surt, escriu-ne l'adreça, per exemple `homeassistant.local:8123`), el servidor de música de l'altaveu de casa, com aparellar el mòbil i què funciona amb les apps de Google.

**La teva privadesa.** El **Micròfon**, la **Càmera** i **Ajuda a millorar Home**: si vols, la pantalla explica un cop al dia com està configurada. Ve activat, és anònim i el pots desactivar aquí mateix. A **Més opcions** veus què s'envia i què no s'envia mai.

**Tot a punt per començar.** Repassa el que s'hi posarà. Toca la fila que vulguis revisar i, quan estigui bé, toca **Comença a fer-la servir**.

La pantalla va dient el que fa. No l'apaguis ni la desendollis mentrestant. Si alguna cosa no surt bé, ho mostra i la resta queda feta. No cal reiniciar, tret que canviïs la MAC de l'aparell.

Ajuda, Monitor, Veu, el Panell web i les altres opcionals es desinstal·len després com qualsevol app.

## On es canvia després

Gairebé tot es canvia a **Configura Home**: el que té posat la pantalla, en tres targetes: **Pantalla**, **Funcions** i **Aparell**. Toca el que vulguis i canvia-ho: es desa en tornar enrere. Amb **Desfés** queda com estava. S'obre:

- A **Configuració**, a **Configura Home**, a la primera pàgina.
- Al launcher, amb el botó **Configura Home** del menú de dalt (Home) o del centre de control (Cupertino).
- Amb la seva icona, entre les apps.

![Configura Home: toca el que vulguis canviar](../imagenes/capturas/ca/configurar-home.webp)

| Què | On, a més de Configura Home |
| --- | --- |
| Android, Home o Cupertino | **Mode de pantalla**: al menú de dalt (Home), al centre de control (Cupertino) o, amb Android, a la configuració ràpida. També al [Panell web](panel-web.md) |
| Idioma | Configuració → Sistema → Idiomes |
| Mida de la lletra | Configuració → Pantalla → Mida de la lletra |
| Wi-Fi | Configuració → Xarxa i Internet, o al menú de dalt del launcher |
| Nom | Configuració → Informació del dispositiu → Nom del dispositiu |
| El del repòs | App Ambiente |
| La veu | App Veu |
| Projectar | App Projectar |
| Gestos o botons | Configuració → Sistema → Gestos → Navegació del sistema |
| Treure o tornar a posar una app | Actualitzacions → Les meves apps de Home |
| Ajuda a millorar Home | App Actualitzacions → Configuració |
