# Panel web

Con el panel web ves cómo está la pantalla y cambias sus ajustes desde el navegador del móvil o del ordenador, sin tocarla. Funciona solo dentro de casa y viene apagado: solo lo tiene quien lo elige.

## Encenderlo

- **En el asistente**, enciende **Panel web** en **Extras**. Queda instalado y encendido.
- **Si actualizaste desde la 2.0**, se ofrece en las novedades, en **Panel web**, con el botón **Encender**: te lleva a **Extras** y allí lo enciendes.
- **Si no lo marcaste**, ponlo desde **Actualizaciones → Mis apps de Home → Quitadas**, con **Instalar**. Se pone apagado.
- **Si ya lo tienes**, abre la app **Panel web** y activa **Encendido**, arriba a la derecha.

Mientras está encendido hay un aviso fijo, «Panel web encendido», con el botón **Apagar**.

## Emparejar el móvil o el ordenador

1. En la pantalla, abre la app **Panel web**. En **Abrir el panel** sale la dirección y un código QR.
2. Escanea el código con el móvil, o escribe la dirección tal cual sale, con el `:8443` del final. Si la escribes sin `https://`, la pantalla te lleva sola a la versión segura.
3. La primera vez, el navegador avisa de que el certificado no es de una autoridad conocida. Es normal: es de esta pantalla. Comprueba que su huella (SHA-256) es la de la app: está en **Abrir el panel**, al tocar **Más detalles**. En el navegador se ve tocando el aviso o el candado junto a la dirección y abriendo los detalles del certificado. Si coincide, continúa.
4. En **Empareja este navegador**, toca **Pedir el código**. En la pantalla sale el código de 6 cifras; vale 2 minutos.
5. Escríbelo en **Código de la pantalla**. Si quieres, ponle un nombre al aparato, para reconocerlo luego en la lista.
6. Toca **Emparejar**.

Ya estás en el panel. Las siguientes veces ese navegador entra directamente, sin código.

> [!TIP]
> Si en la pantalla sale un código que no has pedido, toca **Cerrar** y ese código deja de valer. Alguien de tu red, también el móvil de un invitado conectado a tu Wi-Fi, está intentando emparejar un navegador.

## Qué se puede hacer

| Parte | Qué hay |
| --- | --- |
| Ahora | Qué se ve en la pantalla y si va bien o hay algo que mirar. Con un toque: la pantalla, **Chimenea**, **No molestar**, **Micrófono**, **Proyectar** y **Despertador**. También el brillo, el volumen y la música que suena |
| Pantalla | Cómo la quieres ver: Android, Home o Cupertino. Con Cupertino, la **Esfera**; con Home, qué piezas salen. Y lo que se ve en reposo: la ciudad del tiempo, la noche y el brillo, la lluvia y los vuelos y **Fiestas y cumpleaños**. El fondo y las noticias salen con Android y con Home; el reloj y el diseño, solo con Android. Además, **Letra** y **Despertador** |
| Voz y sonido | Quién te contesta, la palabra de activación, los idiomas de Voz, el volumen de las alarmas y **Altavoz para tu móvil** |
| Proyectar | Encenderlo o apagarlo, quién puede enviar, cortar lo que se recibe y **Enviar a la tele** |
| Juegos | Con [Arcade](arcade.md) en la pantalla: subir juegos, abrirlos allí, guardar una copia de las partidas o devolverla, las colecciones y borrar |
| Versiones | Si Home está al día, bajar e instalar la versión nueva y cada cuánto busca sola. Y las **Apps de Home**, cada una con su estado, para ponerla, quitarla, pararla o reiniciarla |
| Sistema | Cómo va por dentro, el **Registro de Android**, sin datos personales, **Idioma, hora y nombre**, **Privacidad**, quién entra en el panel, los últimos cambios y **Reiniciar…**, con dos confirmaciones en el navegador y una cuenta atrás de 15 segundos en la pantalla, con **Cancelar** |
| Ayuda | Con el botón de arriba: el **Manual de Home**, el mismo de la app Ayuda, para buscar en él y leerlo en el idioma de la página. Con la app Ayuda en la pantalla, también **Contar un problema** y **Mis reportes** |

Lo que nunca se puede hacer desde el panel: cambiar el Wi-Fi o su contraseña, la depuración ADB, el root o los certificados; poner o quitar apps que no sean de Home; usar la cámara o escuchar por el micrófono.

## Contar un problema desde el navegador

En **Ayuda → Contar un problema** cuentas un fallo sin acercarte a la pantalla. No lo envía el navegador: lo envía la app Ayuda de la pantalla, igual que si lo contaras allí, y queda en su lista **Mis reportes**.

1. En **¿De qué es?**, elige la parte de Home que falla.
2. En **Qué pasa**, cuenta qué hacías, qué esperabas y qué ha pasado.
3. Si quieres, marca **Adjuntar el registro del sistema**.
4. Toca **Revisar**. En **Así se envía** ves exactamente lo que va a salir de la pantalla, ya sin correos, direcciones web, IP, MAC, nombres de la red de casa ni claves de acceso.
5. Toca **Enviar**. Te da un código, como `H-7K3Q2M`. La respuesta sale en **Mis reportes**, aquí y en la app Ayuda.

> [!NOTE]
> Sin la app Ayuda en la pantalla, esta parte no sale; el manual, sí. Más en [Contar un problema](contar-un-problema.md).

## Seguro dentro de casa

- Escucha solo en el Wi-Fi de casa y rechaza lo que no venga de ella. No abre nada en el router ni pasa por ninguna nube.
- Todo va cifrado (HTTPS), con un certificado propio de esta pantalla. Su clave se guarda en el almacén de claves de Android y no sale nunca de ella.
- Cada cambio sale un momento en la pantalla y queda apuntado en **Últimos cambios**, con el aparato que lo hizo.
- Un navegador que no se usa en 90 días tiene que volver a emparejarse.

## Si no deja emparejar

| Lo que pasa | Qué hacer |
| --- | --- |
| No sale el código en la pantalla | Abre la app **Panel web** en la pantalla y toca **Emparejar**: sale el código que está en uso o uno nuevo |
| «Ese no es el código. Quedan … intentos.» | Mira bien el código de la pantalla y escríbelo otra vez |
| «El código ha caducado. Pide otro.» | Pasaron los 2 minutos: toca **Pedir el código** otra vez |
| «Demasiados intentos con ese código. Pide otro.» | Pide un código nuevo |
| «Desde este aparato ya no quedan intentos con este código…» | Cada aparato tiene 2 intentos por código. Espera a que caduque, a los 2 minutos, y pide otro |
| «Se han fallado varios códigos seguidos…» | Abre la app **Panel web** en la pantalla y toca **Emparejar** |
| «Espera … segundos antes de pedir otro código.» | Espera lo que dice y vuelve a pedirlo |
| «Ya hay 12 aparatos emparejados. Quita alguno desde la pantalla.» | En la app, en **Aparatos emparejados**, quita alguno que ya no uses |

## Quitar un aparato o apagar el panel

- **En la pantalla**, en la app **Panel web**: en **Aparatos emparejados**, toca **Quitar** en uno o, si hay más de uno, **Quitar todos**.
- **En el navegador**: en **Sistema → Quién entra en este panel**, toca **Quitar** en el que quieras, o abajo **Desemparejar este navegador**. Ese navegador vuelve a pedir el código.
- **Apagarlo**: toca **Apagar** en el aviso o desactiva **Encendido** en la app. Apagado, no hay nada escuchando.
- Si crees que alguien tiene una copia del certificado, en la app, en **Abrir el panel → Más detalles**, toca **Hacer un certificado nuevo** y confírmalo con **Hacer uno nuevo**. La huella cambia y cada navegador avisará una vez más.

## Quitarlo o volver a ponerlo

El panel web se desinstala como cualquier app, y se vuelve a poner desde **Actualizaciones → Mis apps de Home → Quitadas**. Lo tienes en [Quitar o volver a poner apps](quitar-o-poner-apps.md).

- Al volver a ponerlo se instala apagado: abre la app y activa **Encendido**.
- La pantalla hace otro certificado: cada navegador avisará una vez más y habrá que emparejarlos de nuevo.
- Al actualizar el panel, en cambio, el certificado no cambia y los navegadores siguen entrando sin código.
