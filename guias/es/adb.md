# Depuración ADB

ADB deja manejar la pantalla desde un ordenador con órdenes: instalar apps, ver el registro, copiar archivos. Viene desactivado y es solo para quien lo necesite.

> [!WARNING]
> Con ADB activado, quien tenga acceso a tu red puede intentar controlar la pantalla. Actívalo solo mientras lo uses y apágalo al terminar.

## Activarlo

### En el asistente

En **Extras**, abre **Más opciones** y, en **Para expertos**, **Depuración (ADB)**. Activa **Depuración por USB** y, si la quieres sin cable, **Depuración por la red**. Debajo sale la dirección para conectarte, siempre con el puerto 5555. Viene apagada. Después se cambia igual en **Configurar Home**, en la fila **Extras**.

### Desde Ajustes

1. En **Ajustes → Información del dispositivo**, pulsa siete veces **Número de compilación**. Aparecen las **Opciones para desarrolladores**.
2. Entra en **Ajustes → Sistema → Opciones para desarrolladores**.
3. Activa **Depuración por USB** o **Depuración inalámbrica**.

La primera vez que se conecte un ordenador, la pantalla pregunta si lo autorizas.

## Por la red

Con **Depuración por la red** encendida en el asistente, la pantalla escucha siempre en el puerto 5555 y sigue así después de reiniciar. En el ordenador:

`adb connect <IP de la pantalla>:5555`

La primera vez, la pantalla pregunta si autorizas a ese ordenador. La IP sale en el asistente, debajo del interruptor.

Si prefieres la **Depuración inalámbrica** de Android, en **Opciones para desarrolladores**, se vincula con un código (`adb pair`) y su puerto cambia cada vez que se activa.

## Por cable

Hace falta el mismo cable que para instalar Home: en el Rev5, con el adaptador al conector interno. Lo tienes en la [guía de instalación](../INSTALAR.md#2-saber-si-es-rev4-o-rev5-y-conectarlo-al-pc).

> [!IMPORTANT]
> Con el cable USB del ordenador puesto, la pantalla no termina de arrancar. Quítalo antes de reiniciarla.

## Apagarlo

En **Configurar Home → Extras → Para expertos → Depuración (ADB)**, apaga **Depuración por la red** y **Depuración por USB**. Si usaste la de Android, desactiva también **Depuración inalámbrica** en **Opciones para desarrolladores**.
