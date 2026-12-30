# Tauler de Home Assistant

La pantalla pot mostrar el teu tauler de Home Assistant a pantalla completa i obrir-lo sola cada vegada que s'engega. Ho fa Fully Kiosk, que l'assistent instal·la si encens **Tauler de Home Assistant**.

## Com queda configurat

A l'assistent:

1. A **Extres**, obre **Més opcions** i encén **Tauler de Home Assistant**, a **Més apps**.
2. A **On és el teu Home Assistant?**, toca **Connecta** en el que ha trobat o escriu-ne l'adreça, per exemple `homeassistant.local:8123`.

En aplicar, l'assistent baixa Fully Kiosk del seu web, comprova que és l'autèntic, hi posa l'adreça del teu Home Assistant i el deixa com a pantalla d'inici. En acabar, ja surt el teu tauler.

## Si el teu Home Assistant fa servir https amb un certificat propi

Afegeix el certificat a l'assistent, a **Extres → Més opcions → Per a experts → Certificats propis** (un fitxer .crt o .pem), perquè el tauler l'accepti. Ho tens a [IP fixa, MAC i certificats](red-y-certificados.md).

## Canviar l'adreça

L'adreça es canvia a la configuració de Fully Kiosk: llisca des de la vora esquerra per obrir-ne el menú, entra a la configuració i canvia la pàgina d'inici (**Start URL**).

Algunes opcions de Fully són de pagament; per mostrar el tauler no calen.

## Amb Ambiente

Si vols que surti Ambiente de Home amb el tauler:

- A Fully, apaga l'opció per mantenir la pantalla encesa (**Keep Screen On**). Si no, Ambiente no sortirà mai.
- No facis servir alhora l'estalvi de pantalla de Fully.

Més informació a [Ambiente](salvapantallas.md).

## Tornar a l'inici de sempre

Si deixes de fer servir el tauler, canvia la pantalla d'inici: llisca des de dalt, obre **Configuració** amb la roda dentada i ves a **Aplicacions → Aplicacions predeterminades → Aplicació d'inici**. Tria l'inici que tenies; **Trebuchet** és el d'Android. O més fàcil: a **Configura Home → Extres → Més apps**, apaga **Tauler de Home Assistant**. Es treu el tauler i torna el teu inici.
