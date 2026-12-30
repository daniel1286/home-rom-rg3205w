# Depuració ADB

ADB permet controlar la pantalla des d'un ordinador amb ordres: instal·lar apps, veure el registre, copiar fitxers. Ve desactivat i és només per a qui ho necessiti.

> [!WARNING]
> Amb ADB activat, qui tingui accés a la teva xarxa pot intentar controlar la pantalla. Activa'l només mentre el facis servir i apaga'l en acabar.

## Activar-lo

### A l'assistent

A **Extres**, obre **Més opcions** i, a **Per a experts**, **Depuració (ADB)**. Activa **Depuració per USB** i, si la vols sense cable, **Depuració per la xarxa**. A sota surt l'adreça per connectar-t'hi, sempre amb el port 5555. Ve apagada. Després es canvia igual a **Configura Home**, a la fila **Extres**.

### Des de Configuració

1. A **Configuració → Informació del dispositiu**, toca set vegades **Número de compilació**. Apareixen les **Opcions per a desenvolupadors**.
2. Entra a **Configuració → Sistema → Opcions per a desenvolupadors**.
3. Activa **Depuració per USB** o **Depuració sense fil**.

La primera vegada que s'hi connecti un ordinador, la pantalla pregunta si l'autoritzes.

## Per la xarxa

Amb **Depuració per la xarxa** activada a l'assistent, la pantalla escolta sempre al port 5555 i continua així després de reiniciar. A l'ordinador:

`adb connect <IP de la pantalla>:5555`

La primera vegada, la pantalla pregunta si autoritzes aquest ordinador. La IP surt a l'assistent, a sota de l'interruptor.

Si prefereixes la **Depuració sense fil** d'Android, a **Opcions per a desenvolupadors**, es vincula amb un codi (`adb pair`) i el seu port canvia cada vegada que s'activa.

## Per cable

Cal el mateix cable que per instal·lar Home: al Rev5, amb l'adaptador al connector intern. Ho tens a la [guia d'instal·lació](../INSTALAR.md#2-saber-si-es-rev4-o-rev5-y-conectarlo-al-pc).

> [!IMPORTANT]
> Amb el cable USB de l'ordinador connectat, la pantalla no acaba d'arrencar. Treu-lo abans de reiniciar-la.

## Apagar-lo

A **Configura Home → Extres → Per a experts → Depuració (ADB)**, apaga **Depuració per la xarxa** i **Depuració per USB**. Si vas fer servir la d'Android, desactiva també **Depuració sense fil** a **Opcions per a desenvolupadors**.
