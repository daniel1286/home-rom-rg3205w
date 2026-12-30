# Problemas frecuentes

Lo que más pasa y cómo se arregla. Si lo tuyo no está aquí o no se arregla, [cuéntalo](contar-un-problema.md) y verás la respuesta en la propia pantalla.

## Pantalla

### No sale Ambiente

Si estás en el inicio de Home o en el de Cupertino, es normal: tienen su propia pantalla de reposo. Para que salga Ambiente también ahí, enciende **También sobre el inicio** en **Ambiente → Cuándo sale**. Si no, pasa por una de estas dos cosas:

1. En la app **Ambiente**, en **Cuándo sale**, está en **Nunca**. Elige un tiempo.
2. Una app mantiene la pantalla encendida. En Fully Kiosk, apaga su opción **Keep Screen On**.

Más en [Ambiente](salvapantallas.md).

### Se queda en negro al reiniciar

Con el cable USB del ordenador puesto, la pantalla no termina de arrancar. Quita el cable, desenchúfala de la corriente y vuelve a enchufarla.

### No salen los botones Atrás, Inicio y Recientes

Home viene con los tres botones, pero en el inicio de Home y en el de Cupertino no se ven. Si tampoco salen en las demás apps, es que están puestos los gestos. Si prefieres los botones, ve a **Ajustes → Sistema → Gestos → Navegación del sistema** y elige **Navegación con 3 botones**. Los gestos están explicados en [Moverte por Home](moverte-por-home.md).

### El botón de encendido no hace nada

Una pulsación corta apaga la pantalla y una larga abre el menú para apagar o reiniciar. Si usas Fully Kiosk, mira que no tenga activada su opción para desactivar el botón de encendido.

## Proyectar

### El iPhone o el ordenador no ven la pantalla

- Comprueba que los dos están en la misma red Wi-Fi. Las redes de invitados del router no suelen dejar que los aparatos se vean.
- En la app **Proyectar**, mira que esté activado y que en **Desde dónde** esté encendido lo que usas.

### Se ve en negro

Las películas y series de pago no dejan enviarse a otra pantalla por su protección de copia. Lo demás se ve con normalidad.

### Se corta o va a saltos

La imagen va por la Wi-Fi. Acerca la pantalla o el aparato al router y, si puedes, usa la red de 5 GHz. En **Proyectar → Imagen y sonido**, **Como la pantalla** pide menos a la red que **Alta (1080p)**.

## Sonido y Bluetooth

### El altavoz Bluetooth se desconecta

En **Ajustes → Dispositivos conectados**, toca el altavoz, elige **Olvidar** y vuelve a emparejarlo. Tenlo cerca de la pantalla mientras lo haces. Un auricular con micrófono conectado a la pantalla solo suena. Las llamadas del móvil sí se pueden contestar aquí, si conectas el móvil a la pantalla por Bluetooth.

### No suena a la vez que el resto de la casa

Abre la app **Snapcast** y comprueba que está conectada a tu servidor de música. Si el servidor no ve la pantalla, ponle nombre desde el propio servidor. Lo tienes en [Altavoz de casa](altavoz-de-casa.md).

## Wi-Fi y hora

### No sale ninguna red Wi-Fi

En el asistente, o en **Configurar Home → Wi-Fi y nombre**, pulsa **Buscar de nuevo**. Si sigue sin salir ninguna, reinicia la pantalla con una pulsación larga del botón de encendido.

### La hora no es la buena

La pantalla no tiene pila para el reloj: toma la hora de Internet. En **Ajustes → Sistema → Fecha y hora**, comprueba que la hora automática está activada y que la zona horaria es la tuya.

## Actualizaciones

### La actualización no se instala

La app **Actualizaciones** dice por qué. Lo más habitual:

- **Quita el cable USB**: con el cable del ordenador puesto no termina de arrancar.
- **No hay sitio**: hace falta el doble de lo que ocupa la versión. Libera espacio y vuelve a intentarlo.
- **Se ha cortado la conexión**: lo descargado se aprovecha; al volver a intentarlo sigue por donde iba.

Cada aviso está explicado en [Si una actualización no se instala](si-no-se-instala.md). Tus apps, ajustes y datos no se tocan.

### No avisa de las versiones nuevas

En **Actualizaciones → Ajustes**, mira **Búsqueda automática**: si está en **Nunca**, no avisa. Puedes buscar cuando quieras con **Buscar ahora**.

## Panel y apps

### El panel no se abre al encender

Fully Kiosk tiene que ser la app de inicio. Ve a **Ajustes → Aplicaciones → Aplicaciones predeterminadas → Aplicación de inicio** y elige **Fully Kiosk Browser**. Si se abre pero sale en blanco, revisa en Fully la dirección de tu Home Assistant.
