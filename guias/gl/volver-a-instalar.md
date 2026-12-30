# Volver instalar Home

Se queres deixar a pantalla coma nova, ou se algo foi tan mal que non arrinca, pódese volver instalar Home desde un ordenador. Para poñerte ao día non fai falta: abonda con [actualizar](actualizar.md). E se arrinca pero algo non vai ben, proba antes **Reinstalar Home**, en **Actualizacións → Axustes**: non borra as túas apps, axustes nin datos.

> [!WARNING]
> Instalar Home desde o ordenador borra todo o que hai na pantalla: apps, axustes e datos.

Se vés de Home 1.0, fai unha instalación limpa: desde a 1.0 non se actualiza.

## O que fai falta

- Un ordenador con Windows 10 ou 11 de 64 bits.
- O cable USB co que instalaches Home. No Rev5, co adaptador ao conector interno.
- O instalador, [Instalar-Home.exe](https://github.com/daniel1286/home-instalador-rg3205w/releases/latest/download/Instalar-Home.exe), que descarga Home e o instala desde unha xanela.

## Como se fai

A [guía de instalación](../INSTALAR.md) explícao paso a paso. Con Home xa instalado, entrar en fastboot é máis doado que a primeira vez:

- Desde o [recovery](recovery.md): **Reiniciar → Bootloader**.
- Ao recovery éntrase con [ADB](adb.md): `adb reboot recovery`.

## Se non arrinca nin entra en fastboot

Queda o rescate por EDL, o modo de emerxencia do procesador. É para quen ten algo de experiencia: tes isto na [guía de instalación](../INSTALAR.md#11-copia-de-seguridad-y-rescate-por-edl).
