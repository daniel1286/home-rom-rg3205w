<p align="center">
  <img src="img/portada/arranque.gif" width="720" alt="Animación de arranque de Home">
</p>

<p align="center">
  <b>Android 15 para el Askey RG3205W</b><br>
  Una segunda vida para tu pantalla de casa: limpia, cifrada y lista en unos minutos.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Android-15-E0A85A?style=flat-square&labelColor=1B1A18&logo=android&logoColor=E0A85A" alt="Android 15">
  <img src="https://img.shields.io/badge/LineageOS-22.2-E0A85A?style=flat-square&labelColor=1B1A18&logo=lineageos&logoColor=E0A85A" alt="LineageOS 22.2">
  <img src="https://img.shields.io/badge/kernel-6.18-E0A85A?style=flat-square&labelColor=1B1A18&logo=linux&logoColor=E0A85A" alt="Kernel 6.18">
  <img src="https://img.shields.io/badge/licencia-Apache--2.0-E0A85A?style=flat-square&labelColor=1B1A18" alt="Licencia Apache-2.0">
  <a href="https://github.com/daniel1286/home-rom-rg3205w/releases/latest"><img src="https://img.shields.io/github/v/release/daniel1286/home-rom-rg3205w?label=versi%C3%B3n&cacheSeconds=3600&style=flat-square&labelColor=1B1A18&color=E0A85A" alt="Versión"></a>
</p>

<p align="center">
  <a href="https://github.com/daniel1286/home-rom-rg3205w/releases/latest"><b>Descargar</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/daniel1286/home-instalador-rg3205w/releases/latest/download/Instalar-Home.exe"><b>Instalador para Windows</b></a>
  &nbsp;·&nbsp;
  <a href="#qué-trae"><b>Qué trae</b></a>
  &nbsp;·&nbsp;
  <a href="guias/INSTALAR.md"><b>Guía de instalación</b></a>
  &nbsp;·&nbsp;
  <a href="#detalles-técnicos"><b>Detalles técnicos</b></a>
  &nbsp;·&nbsp;
  <a href="README.en.md"><b>English</b></a>
</p>

<br>

> [!NOTE]
> **Ya está la 3.0.** Si tienes la 2.1.1, te llega desde la app Actualizaciones y conserva tus datos y tus apps. Esta vez se baja el sistema completo (1,2 GB), porque cambia casi todo. Para instalarla desde cero, descárgala en **[Releases](https://github.com/daniel1286/home-rom-rg3205w/releases/latest)** y sigue la [guía de instalación](guias/INSTALAR.md), o bájate **[Instalar-Home.exe](https://github.com/daniel1286/home-instalador-rg3205w/releases/latest/download/Instalar-Home.exe)**, que lo descarga e instala con ventana, sin consola. Para enterarte de las próximas versiones, dale a **Watch → Custom → Releases** arriba a la derecha.

## Novedades de Home 3.0

La versión más grande hasta ahora: un kernel nuevo por dentro y tres maneras de usar la pantalla por fuera. Trae también lo que preparé para la 2.2, que no llegué a publicar.

- **Elige tu pantalla.** Home, Cupertino o Android, y cambias cuando quieras. Cada una con su inicio, sus fondos y su música en pantalla.
- **Ambiente.** Es el nuevo nombre del salvapantallas. Trae esferas y fondos nuevos, la chimenea con un toque y alertas de lluvia, aviones y noticias que siguen tu tema.
- **Tu casa y tu calendario, en el inicio.** Las luces y los aparatos de tu Home Assistant y tus citas, a un toque.
- **Arcade** (opcional). Consolas y recreativas de antes, con mando Bluetooth o con el móvil haciendo de mando. No trae juegos: pones los tuyos.
- **Proyectar.** La música por AirPlay tiene su propia pantalla, con la carátula y el volumen.
- **La mascota de Home**, en tu pantalla. Baila cuando suena música.
- **Voz, en español e inglés.** Con la voz de Home puedes dictar sin Internet una vez bajado tu idioma. Si prefieres que conteste Home Assistant u otra app de voz, lo que digas lo recibe ese asistente.
- **Brillo que sigue al sol**, y tú eliges cuánto se atenúa.
- **El micrófono, cuando quieras.** El menú dice qué app usa el micrófono o la cámara, y lo cortas desde ahí.
- **Mis apps de Home.** Para, quita o vuelve a instalar las apps de Home desde un solo sitio.
- **El botón de reset pregunta antes de borrar**, y lo confirmas dos veces.
- **Por dentro, casi todo nuevo.** Kernel Linux 6.18 en lugar del 4.9, gráficos con Mesa y Wi-Fi, vídeo y Bluetooth con los controladores libres de Linux.

Antes de actualizar, ten en cuenta que **Vulkan no está en esta versión** (lo tengo previsto para la 3.0.1) y que **no se puede volver a una versión anterior** sin borrar la pantalla. El detalle está en la [release](https://github.com/daniel1286/home-rom-rg3205w/releases/latest).

## Novedades de Home 2.1.1

Una versión de pulido sobre la 2.1, para que todo vaya más fino. Si tienes la 2.1, te llega desde la app Actualizaciones sin borrar nada, y solo se bajan unos 39 MB.

- **Más fluida.** La pantalla sube el procesador justo cuando hace falta: al tocarla, al desplazarte y al abrir una app. En nuestras pruebas, Ajustes abre un 14 % antes y los tirones al desplazarse bajan de un 3 % a menos del 1 %.
- **El asistente de voz, en un banner.** Al decir la palabra de activación ya no se abre una ventana encima de todo: sale un banner abajo y tu panel sigue a la vista.
- **La cinta del salvapantallas, sin cortes.** El tiempo, los titulares y los avisos pasan seguidos, como un rótulo de noticias, y con todo el ancho para el texto.
- **WiFi más estable.** Proyectar ya no escanea el WiFi cada segundo para que lo encuentren, y se aplican ajustes de la antena que no se estaban aplicando.
- **Proyectar, más seguro.** Lo que llega del iPhone, el iPad y el Mac se procesa en una app aparte, sin permisos especiales.
- **Al actualizar, «Todo listo» y lo nuevo.** Tras instalar una versión sale «Todo listo» y, desde ahí, las novedades para configurar lo que trae.
- **Y además:** el gesto de atrás con vista previa en todas las apps de Home, las licencias de las apps de otros autores en Ajustes > Información legal y muchos arreglos pequeños.

## Novedades de Home 2.1

Si tienes la 2.0, te llega desde la app Actualizaciones sin borrar nada, y solo se baja lo que cambia.

- **Salvapantallas, una app nueva de Home.** Cuando no usas la pantalla, enseña lo útil de un vistazo: la hora y el tiempo sobre fondos que cambian solos según la fecha, la hora y el tiempo, y un faldón con titulares y avisos, del tamaño que elijas. Cuando importa, sale una alerta a pantalla completa: el despertador, la lluvia que se acerca, un avión que pasa cerca o el boletín de noticias de cada hora. Sin cuentas ni claves: el tiempo sale de Open-Meteo, los vuelos de datos ADS-B abiertos y las noticias de los RSS que elijas.
- **Proyectar.** Envía a la pantalla la imagen y el sonido del iPhone, el Mac, Windows (Win + K) o Android, y fotos, vídeos y música. Tú eliges quién puede enviar.
- **Voz sin Internet** (opcional). Dicta con el micrófono del teclado y pide alarmas, temporizadores, el tiempo o que abra una app. El modelo de tu idioma se baja una vez y después todo pasa en la pantalla.
- **Panel web** (opcional, apagado de serie). Maneja la pantalla desde el navegador del móvil o del ordenador, solo dentro de casa, con HTTPS y emparejando cada navegador con un código.
- **App Ayuda.** El manual de Home dentro de la pantalla, en seis idiomas, y desde ahí puedes contar un problema y ver la respuesta. Si no la quieres, se desinstala como cualquier app.
- **App Monitor** (opcional). Procesador, memoria, temperaturas y red, en directo.
- **Las apps de Home se ponen al día solas**, sin reiniciar y sin esperar a otra versión de Home.
- **Tamaño del texto** para todas las apps de Home, y **gestos o los tres botones de siempre**, a elegir.
- **Bluetooth arreglado.** Los altavoces y auriculares se quedan conectados y suenan, funcionan teclados y mandos, y se puede apagar y encender sin reiniciar.
- **Actualizaciones mucho más pequeñas.** En lugar del sistema entero (más de 1 GB), se descarga solo lo que cambia desde tu versión. Y si algo se estropea, Actualizaciones puede volver a instalar el sistema completo sin borrar tus datos.
- **Ayuda a mejorar Home** (viene activado y lo apagas cuando quieras). Cuenta una vez al día cómo está la pantalla y si las actualizaciones salen bien, sin nada que diga quién eres. [Qué se envía, exactamente](docs/estadisticas.md).


## Qué es Home

El Askey RG3205W tiene más hardware del que su software deja ver: un Snapdragon 625 de ocho núcleos, pantalla de 8 pulgadas, dos altavoces y cuatro micrófonos. El software de fábrica se quedó en Android 8.1, con un kernel de 32 bits, el parche de seguridad de octubre de 2021 y las apps del operador.

Home es Android 15 compilado desde el código de LineageOS solo para este aparato. No es la ROM de otro móvil adaptada: el kernel, los controladores y el árbol de dispositivo están hechos o ajustados para el RG3205W, y no lleva nada que no hayas elegido tú.

La primera vez que la enciendes, un asistente te pregunta para qué la quieres y la deja lista en unos minutos:

- **Panel de Home Assistant**, en la pared o en la encimera, siempre encendido y a pantalla completa.
- **Altavoz de casa**, sonando a la vez que el resto de altavoces con Snapcast.
- **Tablet de 8 pulgadas**, con las apps que instales desde Aurora Store o F-Droid.

| | Software de fábrica | Home 3.0 |
|---|---|---|
| Android | 8.1 | 15 (LineageOS 22.2) |
| Kernel | 3.18, 32 bits | 6.18, 64 bits |
| Parche de seguridad | Octubre de 2021 | Diciembre de 2026 |
| Apps preinstaladas | Las del operador | Solo las que eliges |

## Qué trae

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>Android 15 de verdad</h3>
      Hecho para este aparato y en horizontal, como una tablet de 8 pulgadas. Wi-Fi, Bluetooth, altavoces, micrófonos y cámara funcionando.
    </td>
    <td width="50%" valign="top">
      <h3>Listo en unos minutos</h3>
      Un asistente al encenderla por primera vez que pregunta lo justo. En español, inglés, catalán, gallego, euskera y portugués.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Panel de Home Assistant</h3>
      Si lo eliges, instala Fully Kiosk desde su web oficial y abre tu panel a pantalla completa cada vez que se enciende.
    </td>
    <td valign="top">
      <h3>Altavoz de casa</h3>
      Con Snapcast suena a la vez que el resto de altavoces de la casa. Y con droidVNC-NG la manejas desde el PC. Las dos cosas son opcionales.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Tus apps, sin cuenta de Google</h3>
      Aurora Store para las apps de Google Play, F-Droid para las libres y microG para las que necesitan los servicios de Google. Vienen apagadas y las enciendes tú.
    </td>
    <td valign="top">
      <h3>Se actualiza sola</h3>
      Cuando publico una versión nueva aquí, la app Actualizaciones te avisa y tú eliges cuándo instalarla. Las apps de Home se ponen al día solas. Conserva tus datos y apps, sigue por donde iba si se corta el Wi-Fi y solo acepta actualizaciones firmadas por mí.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>Tus datos, cifrados</h3>
      Si alguien se lleva el aparato, no puede leer lo que tienes guardado. SELinux va en modo estricto y lleva el parche de seguridad de diciembre de 2026.
    </td>
    <td valign="top">
      <h3>Sin nada que te espíe</h3>
      Sin apps del operador. Por su cuenta solo pregunta a la dirección de Home si hay actualizaciones, y eso solo cuenta cuántas pantallas hay en cada versión, sin identificador ni IP. «Ayuda a mejorar Home» cuenta una vez al día cómo va la pantalla, de forma anónima: viene activado y se apaga cuando quieras (<a href="docs/estadisticas.md">qué se envía</a>). Y root con Magisk para quien lo quiera.
    </td>
  </tr>
</table>

## Así se ve

### Encendido

Primero sale el splash y, mientras Android carga, la animación de arranque que tienes arriba.

<p align="center">
  <img src="img/arranque/splash.png" width="640" alt="Splash de Home">
</p>

### Asistente de configuración

Una pregunta por pantalla, en cuatro partes: lo básico, tu pantalla, la voz y los extras. Con **Usar lo recomendado** vas directo al repaso final, y todo se cambia después en Configurar Home.

<table>
  <tr>
    <td width="50%"><img src="guias/imagenes/capturas/es/modo-de-pantalla.webp" alt="Modo de pantalla: Android, Home o Cupertino"></td>
    <td width="50%"><img src="guias/imagenes/capturas/es/configurar-home.webp" alt="Configurar Home: todo lo que tiene puesto la pantalla"></td>
  </tr>
  <tr>
    <td align="center"><sub>Modo de pantalla: Android, Home o Cupertino</sub></td>
    <td align="center"><sub>Configurar Home: todo lo que tiene puesto la pantalla</sub></td>
  </tr>
</table>

### Las pantallas

<table>
  <tr>
    <td width="50%"><img src="guias/imagenes/capturas/es/inicio.webp" alt="El inicio de Home"></td>
    <td width="50%"><img src="guias/imagenes/capturas/es/cupertino-inicio.webp" alt="El inicio de Cupertino"></td>
  </tr>
  <tr>
    <td align="center"><sub>El inicio de Home</sub></td>
    <td align="center"><sub>El inicio de Cupertino</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="guias/imagenes/capturas/es/salvapantallas-inicio.webp" alt="Ambiente: qué se ve cuando nadie la usa"></td>
    <td width="50%"><img src="guias/imagenes/capturas/es/centro-de-control.webp" alt="El centro de control de Cupertino"></td>
  </tr>
  <tr>
    <td align="center"><sub>Ambiente: qué se ve cuando nadie la usa</sub></td>
    <td align="center"><sub>El centro de control de Cupertino</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="guias/imagenes/capturas/es/proyectar.webp" alt="Proyectar, para recibir desde el móvil o el ordenador"></td>
    <td width="50%"><img src="guias/imagenes/capturas/es/monitor.webp" alt="Monitor: la pantalla por dentro"></td>
  </tr>
  <tr>
    <td align="center"><sub>Proyectar, para recibir desde el móvil o el ordenador</sub></td>
    <td align="center"><sub>Monitor: la pantalla por dentro</sub></td>
  </tr>
</table>

### Actualizaciones

La app Actualizaciones pregunta a la dirección de Home si hay una versión nueva, te enseña qué trae y la baja cuando tú quieras. Antes de bajarla entera comprueba la firma, que sea más nueva y el tamaño, y rechaza la que no cuadre. Al instalarla, el aparato reinicia en el TWRP, que enseña el progreso, y vuelve solo a Home.

<table>
  <tr>
    <td width="50%"><img src="guias/imagenes/capturas/es/actualizaciones.webp" alt="Al día"></td>
    <td width="50%"><img src="guias/imagenes/capturas/es/novedades.webp" alt="Las novedades de la versión"></td>
  </tr>
  <tr>
    <td align="center"><sub>Al día</sub></td>
    <td align="center"><sub>Las novedades de la versión</sub></td>
  </tr>
</table>

### Fondos de pantalla

<table>
  <tr>
    <td width="25%"><img src="img/fondos/plataforma.png" alt="Plataforma"></td>
    <td width="25%"><img src="img/fondos/rejilla.png" alt="Rejilla"></td>
    <td width="25%"><img src="img/fondos/polvo.png" alt="Polvo de luz"></td>
    <td width="25%"><img src="img/fondos/claro.png" alt="Claro"></td>
  </tr>
  <tr>
    <td align="center"><sub>Plataforma (de serie)</sub></td>
    <td align="center"><sub>Rejilla</sub></td>
    <td align="center"><sub>Polvo de luz</sub></td>
    <td align="center"><sub>Claro</sub></td>
  </tr>
</table>

### Cómo se maneja

Home viene con los tres botones de Android: Atrás, Inicio y Recientes. Si prefieres los gestos, como en los móviles de ahora, se ponen en un momento; te lo explico en la [guía](guias/INSTALAR.md#moverte-por-home).

<p align="center">
  <img src="img/guia/es/gestos.svg" width="720" alt="Gestos de Android: Atrás, Inicio y Recientes">
</p>

## Qué vas a necesitar

- Un Askey RG3205W, Rev4 o Rev5.
- Un PC con Windows 10 u 11 de 64 bits.
- Un cable USB para conectarlo al PC. El Rev5 necesita además un adaptador al conector interno J4902 ([cómo saber cuál tienes](guias/INSTALAR.md#2-saber-si-es-rev4-o-rev5-y-conectarlo-al-pc)).

## Instalación

La **[guía de instalación](guias/INSTALAR.md)** lo explica todo paso a paso y con dibujos, pensada para quien no ha instalado nunca una ROM.

Si usas Windows, lo más fácil es **[Instalar-Home.exe](https://github.com/daniel1286/home-instalador-rg3205w/releases/latest/download/Instalar-Home.exe)**: descarga Home, fastboot y el driver USB, desbloquea el bootloader e instala, todo con ventana y con la guía dentro. No hace falta instalarlo, y su código está en [home-instalador-rg3205w](https://github.com/daniel1286/home-instalador-rg3205w). Si Windows dice «Windows protegió su PC», pulsa **Más información** y **Ejecutar de todas formas**.

En resumen:

1. Abrir el aparato para saber si es Rev4 o Rev5 y conectarlo al PC.
2. Instalar los drivers USB de Google en Windows.
3. Entrar en modo fastboot con los botones y desbloquear el bootloader si hace falta.
4. Ejecutar el instalador que viene en el zip, o [Instalar-Home.exe](https://github.com/daniel1286/home-instalador-rg3205w/releases/latest/download/Instalar-Home.exe), que se descarga Home él solo.
5. Reiniciar y seguir el asistente.

> [!WARNING]
> Instalarla borra todos los datos del aparato. Cambiar el software puede anular la garantía, así que hazlo bajo tu responsabilidad.

## Preguntas frecuentes

**¿Necesito una cuenta de Google?**
No. Aurora Store descarga las apps de Google Play sin cuenta y F-Droid trae las apps libres. Si quieres usar tu cuenta, está microG, pero no he probado a iniciar sesión con ella: si lo haces, cuéntame cómo te va.

**¿Se borran mis datos al actualizar?**
No. Solo borra la instalación desde el PC. Las actualizaciones de la app Actualizaciones conservan tus apps, ajustes y datos.

**¿Cómo activo ADB o root?**
En el asistente o después en Configurar Home: **Extras → Más opciones → Para expertos**. Lo explica la [guía](guias/INSTALAR.md#9-actualizaciones-adb-y-root).

**¿Puedo usar gestos en vez de botones?**
Sí. En **Ajustes → Sistema → Gestos → Navegación del sistema**, elige **Navegación por gestos**. Está explicado en la [guía](guias/INSTALAR.md#moverte-por-home).

**¿Puedo volver al software de fábrica?**
Antes de instalar, haz la copia completa por EDL que explica la [guía](guias/INSTALAR.md#11-copia-de-seguridad-y-rescate-por-edl). Es la única forma de guardar el software de fábrica y los datos propios de tu aparato.

**¿Funciona en el mío?**
Home es para el Askey RG3205W, Rev4 y Rev5. Si algo no te va, cuéntamelo en un informe de prueba.

## ¿Ya lo has instalado?

Cuéntame cómo te ha ido en un **[informe de prueba](https://github.com/daniel1286/home-rom-rg3205w/issues/new?template=informe_prueba.yml)**. Son dos minutos: tu revisión (Rev4 o Rev5), la versión de Home que has instalado y qué funciona y qué no. Con cada informe sé en qué aparatos va bien Home y qué tengo que mejorar.

Para dudas, fallos o ideas, abre una incidencia en **[Issues](https://github.com/daniel1286/home-rom-rg3205w/issues)**.

## Detalles técnicos

Para quien quiera saber qué hay por dentro.

<details>
<summary><b>Hardware y cómo lo usa Home</b></summary>
<br>

| Componente | Hardware | En Home |
|---|---|---|
| Sistema | — | LineageOS 22.2 (Android 15) compilado desde el código, con su propio árbol de dispositivo. Android y las apps van en 64 bits; los servicios de seguridad del fabricante siguen en 32 |
| Procesador | Snapdragon 625 (APQ8053), 8 × Cortex-A53 | Kernel Linux 6.18, con su propio árbol de dispositivo |
| Gráficos | Adreno 506 | Controlador libre de Linux y Mesa (freedreno), compilado desde el código. OpenGL ES; Vulkan, previsto para la 3.0.1 |
| Pantalla | 8", 1280 × 800, panel HX8394-D | Tiempos del panel del fabricante en el árbol de dispositivo |
| Táctil | Goodix GT9xx | Controlador del kernel adaptado a los pines del RG3205W |
| Audio | Códec WCD9335, 2 altavoces y 4 micrófonos | Controladores de sonido en el kernel y HAL de audio de AOSP |
| Wi-Fi | QCA9379, 2,4 y 5 GHz | ath10k, el controlador libre de Linux |
| Bluetooth | QCA9379 por UART | Controlador de Linux (hci_qca) en el kernel y HAL de Bluetooth de AOSP |
| Cámara | OV2735 | libcamera, compilado desde el código y en 64 bits |
| Brillo | Retroiluminación del panel | HAL de luces propio |
| Alimentación | Siempre enchufado, sin batería | HAL propio: Android sabe que no hay batería y no avisa de batería baja |
| Temperatura | Sensores del procesador | HAL térmico propio |
| Reloj | Sin pila | Servicio propio que guarda la hora entre reinicios |
| Contenido protegido | — | Widevine L3 |

</details>

<details>
<summary><b>Seguridad y actualizaciones</b></summary>
<br>

| | En Home |
|---|---|
| Compilación | `user`, la de producción. Firmada con claves propias que no se publican |
| SELinux | Modo estricto, con reglas escritas para este hardware |
| Parche de seguridad | Diciembre de 2026 |
| Datos | Cifrado por ficheros (FBE) |
| Actualizaciones | App propia, Actualizaciones, que pregunta a la dirección de Home. Solo instala paquetes con mi firma y de una versión más nueva; los instala el TWRP sin borrar datos. También se abre desde Ajustes |
| Root | Magisk viene incluido, pero el root está apagado de serie. Se activa en el asistente o en Configurar Home, en «Para expertos» ([cómo](guias/INSTALAR.md#9-actualizaciones-adb-y-root)) |
| Recovery | TWRP con el diseño de Home, con su propia pantalla para instalar actualizaciones |
| Depuración | ADB desactivado de serie. Se activa en el asistente o en las opciones para desarrolladores, por USB o por Wi-Fi ([cómo](guias/INSTALAR.md#9-actualizaciones-adb-y-root)) |

</details>

## Código

Cada release trae el código del kernel (`Home-<versión>-kernel-src.tar.gz`) y del recovery (`Home-<versión>-twrp-src.tar.gz`) con el que se ha compilado esa versión. El de Proyectar, Voz, Arcade, libcamera y Mesa va en `Home-<versión>-src.tar.gz`.

## Créditos

Home no existiría sin el trabajo de mucha gente:

- [LineageOS](https://lineageos.org), la base del sistema.
- [Linux](https://kernel.org), de donde sale el kernel, y [Qualcomm CodeLinaro](https://git.codelinaro.org/clo/la).
- [Mesa](https://mesa3d.org) y [libcamera](https://libcamera.org), los gráficos y la cámara.
- [microG](https://microg.org), para las apps que necesitan los servicios de Google.
- [xiaomi-msm8953-devs](https://github.com/xiaomi-msm8953-devs/android_kernel_xiaomi_msm8953), que me sirvió de referencia para el kernel de msm8953.
- [zry98/movistar-home-hacks](https://github.com/zry98/movistar-home-hacks), por documentar el hardware, el desbloqueo y el modo EDL.
- [TWRP](https://twrp.me), [Magisk](https://github.com/topjohnwu/Magisk), [Aurora Store](https://gitlab.com/AuroraOSS/AuroraStore), [F-Droid](https://f-droid.org), [Snapcast](https://github.com/badaix/snapdroid), [droidVNC-NG](https://github.com/bk138/droidVNC-NG) y [RetroArch y libretro](https://www.libretro.com).

## Licencia

El código propio de Home va bajo la [Apache License 2.0](LICENSE), salvo Proyectar, Voz y Arcade, que van bajo la GPL-3.0. Los emuladores de Arcade los compila el proyecto libretro, y cuatro de ellos no se pueden vender: Snes9x, Genesis Plus GX, FinalBurn Neo y MAME 2003-Plus. El kernel va bajo la GPL-2.0, como Linux, y TWRP y las apps de terceros mantienen sus propias licencias.

<br>

<p align="center">
  <sub>Home es un proyecto independiente, sin relación con Askey ni con ningún operador. Todas las marcas pertenecen a sus respectivos propietarios.</sub>
</p>
