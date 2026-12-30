# Panel de Home Assistant

La pantalla puede enseñar tu panel de Home Assistant a pantalla completa y abrirlo sola cada vez que se enciende. Lo hace Fully Kiosk, que el asistente instala si enciendes **Panel de Home Assistant**.

## Cómo queda configurado

En el asistente:

1. En **Extras**, abre **Más opciones** y enciende **Panel de Home Assistant**, en **Más apps**.
2. En **¿Dónde está tu Home Assistant?**, toca **Conectar** en el que ha encontrado o escribe su dirección, por ejemplo `homeassistant.local:8123`.

Al aplicar, el asistente baja Fully Kiosk de su web, comprueba que es el de verdad, le pone la dirección de tu Home Assistant y lo deja como pantalla de inicio. Al terminar, ya sale tu panel.

## Si tu Home Assistant usa https con un certificado propio

Añade el certificado en el asistente, en **Extras → Más opciones → Para expertos → Certificados propios** (un fichero .crt o .pem), para que el panel lo acepte. Lo tienes en [IP fija, MAC y certificados](red-y-certificados.md).

## Cambiar la dirección

La dirección se cambia en los ajustes de Fully Kiosk: desliza desde el borde izquierdo para abrir su menú, entra en sus ajustes y cambia la página de inicio (**Start URL**).

Algunas opciones de Fully son de pago; para enseñar el panel no hacen falta.

## Con Ambiente

Si quieres que salga Ambiente de Home con el panel:

- En Fully, apaga su opción para mantener la pantalla encendida (**Keep Screen On**). Si no, Ambiente no sale nunca.
- No uses a la vez el salvapantallas de Fully.

Más en [Ambiente](salvapantallas.md).

## Volver al inicio de siempre

Si dejas de usar el panel, cambia la pantalla de inicio: desliza desde arriba, abre **Ajustes** con la rueda y ve a **Aplicaciones → Aplicaciones predeterminadas → Aplicación de inicio**. Elige el inicio que tenías; **Trebuchet** es el de Android. O más fácil: en **Configurar Home → Extras → Más apps**, apaga **Panel de Home Assistant**. Se quita el panel y vuelve tu inicio.
