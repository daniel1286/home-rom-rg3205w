# Depuración ADB

ADB permite manexar a pantalla desde un ordenador con ordes: instalar apps, ver o rexistro, copiar ficheiros. Vén desactivado e é só para quen o precise.

> [!WARNING]
> Co ADB activado, quen teña acceso á túa rede pode tentar controlar a pantalla. Actívao só mentres o uses e apágao ao rematar.

## Activalo

### No asistente

En **Extras**, abre **Máis opcións** e, en **Para expertos**, **Depuración (ADB)**. Activa **Depuración por USB** e, se a queres sen cable, **Depuración pola rede**. Debaixo aparece o enderezo para conectarte, sempre co porto 5555. Vén apagada. Despois cámbiase igual en **Configurar Home**, na fila **Extras**.

### Desde Configuración

1. En **Configuración → Acerca do dispositivo**, toca sete veces **Número de compilación**. Aparecen as **Opcións de programador**.
2. Entra en **Configuración → Sistema → Opcións de programador**.
3. Activa **Depuración por USB** ou **Depuración sen fíos**.

A primeira vez que se conecte un ordenador, a pantalla pregunta se o autorizas.

## Pola rede

Con **Depuración pola rede** acendida no asistente, a pantalla escoita sempre no porto 5555 e segue así despois de reiniciar. No ordenador:

`adb connect <IP da pantalla>:5555`

A primeira vez, a pantalla pregunta se autorizas ese ordenador. A IP aparece no asistente, debaixo do interruptor.

Se prefires a **Depuración sen fíos** de Android, en **Opcións de programador**, vincúlase cun código (`adb pair`) e o seu porto cambia cada vez que se activa.

## Por cable

Fai falta o mesmo cable que para instalar Home: no Rev5, co adaptador ao conector interno. Tes isto na [guía de instalación](../INSTALAR.md#2-saber-si-es-rev4-o-rev5-y-conectarlo-al-pc).

> [!IMPORTANT]
> Co cable USB do ordenador posto, a pantalla non remata de arrincar. Quítao antes de reiniciala.

## Apagalo

En **Configurar Home → Extras → Para expertos → Depuración (ADB)**, apaga **Depuración pola rede** e **Depuración por USB**. Se usaches a de Android, desactiva tamén **Depuración sen fíos** en **Opcións de programador**.
