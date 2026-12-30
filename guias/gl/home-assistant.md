# Panel de Home Assistant

A pantalla pode amosar o teu panel de Home Assistant a pantalla completa e abrilo soa cada vez que se acende. Faino Fully Kiosk, que o asistente instala se acendes **Panel de Home Assistant**.

## Como queda configurado

No asistente:

1. En **Extras**, abre **Máis opcións** e acende **Panel de Home Assistant**, en **Máis apps**.
2. En **Onde está o teu Home Assistant?**, toca **Conectar** no que atopou ou escribe o seu enderezo, por exemplo `homeassistant.local:8123`.

Ao aplicar, o asistente descarga Fully Kiosk da súa web, comproba que é o de verdade, ponlle o enderezo do teu Home Assistant e déixao como pantalla de inicio. Ao rematar, xa aparece o teu panel.

## Se o teu Home Assistant usa https cun certificado propio

Engade o certificado no asistente, en **Extras → Máis opcións → Para expertos → Certificados propios** (un ficheiro .crt ou .pem), para que o panel o acepte. Tes isto en [IP fixa, MAC e certificados](red-y-certificados.md).

## Cambiar o enderezo

O enderezo cámbiase na configuración de Fully Kiosk: esvara desde o bordo esquerdo para abrir o seu menú, entra na súa configuración e cambia a páxina de inicio (**Start URL**).

Algunhas opcións de Fully son de pagamento; para amosar o panel non fan falta.

## Con Ambiente

Se queres que apareza Ambiente de Home co panel:

- En Fully, apaga a súa opción para manter a pantalla acendida (**Keep Screen On**). Se non, Ambiente non aparece nunca.
- Non uses á vez o protector de pantalla de Fully.

Máis en [Ambiente](salvapantallas.md).

## Volver ao inicio de sempre

Se deixas de usar o panel, cambia a pantalla de inicio: esvara desde arriba, abre **Configuración** coa roda dentada e vai a **Aplicacións → Aplicacións predeterminadas → Aplicación de inicio**. Escolle o inicio que tiñas; **Trebuchet** é o de Android. Ou máis doado: en **Configurar Home → Extras → Máis apps**, apaga **Panel de Home Assistant**. Quítase o panel e volve o teu inicio.
