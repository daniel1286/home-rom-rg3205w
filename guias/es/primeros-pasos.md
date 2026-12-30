# Primeros pasos

La primera vez que se enciende, Home abre un asistente que deja la pantalla lista en unos minutos. Hace una pregunta por pantalla, en cuatro partes: lo básico, tu pantalla, la voz y los extras. Aquí tienes qué pregunta cada una, qué conviene elegir y dónde se cambia después.

## Antes de empezar

- La pantalla tiene que estar enchufada. No tiene batería: si se desenchufa, se apaga.
- Ten a mano la contraseña de tu Wi-Fi.
- Si la vas a usar de panel de Home Assistant o de altavoz de casa, deja encendido tu servidor: el asistente lo busca en la red.

Arriba ves en qué parte estás y, abajo, **Atrás** y **Siguiente**. Con el Wi-Fi conectado sale también **Usar lo recomendado**, que te lleva al repaso final con todo elegido. Lo que casi nadie necesita va plegado en **Más opciones**, dentro de cada pregunta. Casi nada se aplica hasta el final, así que puedes ir y volver sin miedo.

## Lo básico

**Idioma.** «¿En qué idioma te hablo?». El asistente cambia al momento y la pantalla se queda en ese idioma. En **Más opciones**, la zona horaria (Península y Baleares, Canarias, Ceuta y Melilla o Portugal), si la hora se toma de Internet, el formato de 24 horas y tu ciudad, de donde salen el tiempo, el sol, la lluvia y los aviones.

**Wi-Fi.** Elige tu red, escribe la contraseña y pulsa **Conectar**. Si no sale, pulsa **Buscar de nuevo**. Puedes seguir con **Seguir sin Wi-Fi**, pero sin conexión no se puede instalar el panel de Home Assistant ni poner la hora automática. En **Más opciones** está el **Nombre de la pantalla**: cómo se llamará en tu red, por Bluetooth y al proyectar. Si tienes más de una en casa, ponle el de la habitación: Salón, Cocina, Entrada… Ahí están también la IP fija y la dirección MAC, que tienen su guía: [IP fija, MAC y certificados](red-y-certificados.md).

**Buscando actualizaciones.** Con la Wi-Fi conectada, el asistente mira si hay una versión nueva de Home. Si está al día, lo dice y sigue solo. Si hay una nueva, te enseña lo que trae: **Actualizar ahora** la baja e instala, la pantalla se reinicia sola y el asistente sigue donde estabas; **Más tarde** sigue el asistente y la deja esperando en Actualizaciones. Sin conexión, sigue solo. Las apps de Home se ponen al día solas.

**Letra.** Pequeña, Normal o Grande. Viene en Normal. Al tocar una, toda la pantalla cambia para que veas cómo queda. Vale para todas las apps de Home, Ambiente incluido. En **Más opciones** se agranda también Ajustes, el teclado y las apps que instales, por si se te quedan pequeños.

## Tu pantalla

**¿Cómo quieres ver la pantalla?** Elige una de las tres:

| Opción | Cómo es |
| --- | --- |
| **Android** (modo normal) | El inicio de LineageOS, con el aspecto de Home, como una tableta. Cuando nadie la usa, puede salir Ambiente |
| **Home** (modo launcher) | La hora grande, el tiempo y las noticias; las apps, en el cajón. Cuando nadie la usa, sigue igual |
| **Cupertino** (modo launcher) | La hora, el tiempo, el calendario y la casa en tarjetas. Cuando nadie la usa, sale una esfera a pantalla completa |

![Las tres formas de usar la pantalla: Android, Home y Cupertino](../imagenes/capturas/es/modo-de-pantalla.webp)

Home y Cupertino son el launcher de Home, cada uno con su aspecto. Están explicados en [El inicio de Home](inicio-de-home.md). Se cambia cuando quieras en **Modo de pantalla**. En **Más opciones** eliges cómo te mueves por la pantalla: con **Botones**, a la vista abajo en las apps (viene así), o con **Gestos**. Cambia al momento. Está explicado en [Moverte por Home](moverte-por-home.md).

Debajo, en **Claro u oscuro**, eliges si se ve **Claro**, **Oscuro** o **Automático**, que se pone oscuro de noche, a la vez que la noche de Ambiente. Cupertino viene en claro y Home, en oscuro. Vale también para Ajustes y las demás apps.

**¿Qué se ve cuando nadie la usa?** Lo que sale cuando lleva un rato sin que nadie la toque. Al tocarla, vuelve lo de siempre. Las opciones dependen de lo que elegiste arriba:

- Con Android o con Home: **Hora y tiempo**, sobre un fondo en vídeo; **Hora y tiempo, en quieto**, sobre una foto que no se mueve, que es lo que menos gasta; o **Chimenea**.
- Con Cupertino: **Sus esferas**. Se cambian en el propio inicio.

En **Más opciones**: con Android, tras cuánto rato sale; con Android o con Home, **Cómo se ve**, para elegir el fondo y lo que enseña; **Apagar la pantalla del todo**, si prefieres que no se quede nada encendido; **Atenuar la pantalla tras** (de serie, a los 5 minutos sin tocarla baja el brillo; al tocarla vuelve) y **Brillo al atenuarse**; y **La noche y el brillo**. Todo esto se cambia después en la app Ambiente, menos apagar la pantalla del todo, que está en **Configurar Home → Reposo**.

**¿Qué te cuenta Ambiente?** Sale con Android, si has elegido que salga Ambiente. Eliges tu ciudad y si quieres avisos de lluvia, de aviones, el boletín de noticias y el despertador. En **Más opciones**, qué enseña, las noticias, las notificaciones, las fiestas y tus líneas. Todo se cambia luego en la app Ambiente.

## Voz

**¿Quieres hablarle a la pantalla?** Elige quién te contesta. La palabra de activación se oye en la pantalla, sin Internet.

| Opción | Qué hace |
| --- | --- |
| **No** | Sin asistente de voz |
| **Home** | Alarmas, temporizadores, el tiempo o abrir una app. Todo en la pantalla, sin Internet. Lo que dices no se guarda ni sale de la pantalla |
| **Otra app de voz** | Contesta la app de otro asistente, si la tienes. Lo que digas tras la palabra sale de casa. Necesita esa app con tu cuenta y las **Apps de Google**, en **Extras** |
| **Home Assistant** | Contesta tu Home Assistant, dentro de la red de casa |

Con cualquiera menos **No**, se instala la app Voz y se baja el idioma de la pantalla. En **Más opciones**, la **Palabra de activación**, para llamarlo sin tocar nada. Lo tienes todo en [Voz](voz.md).

## Extras

**¿Qué más quieres que haga?** Enciende lo que vayas a usar: lo que dejes apagado no se instala ni se queda funcionando.

| Opción | Para qué |
| --- | --- |
| Proyectar | Lo que se ve y suena en tu iPhone, Mac, Windows o Android, en esta pantalla. Al encenderla, en **Recibir de** eliges de qué aparatos |
| Altavoz para tu móvil | La música del móvil suena aquí por Bluetooth |
| Panel web | Manejar la pantalla desde el navegador del móvil o del ordenador, dentro de casa |
| Apps de Google (microG) | Para apps de Google Play como YouTube o Netflix. Usa unos 100 MB de memoria mientras funciona |

En **Más opciones**:

- **Más apps**: Monitor, [Arcade](arcade.md), Ayuda, el **Panel de Home Assistant** (tu panel a pantalla completa, que se abre solo al encender), el **Altavoz de casa** (suena a la vez que el resto de altavoces, con tu servidor de música), **Manejar la pantalla desde el ordenador**, F-Droid, Aurora Store y, si las quieres, **Calendario**, **Grabadora**, **Música** y **Galería**, que se bajan al elegirlas.
- **Quién puede enviar** a Proyectar. **Con código la primera vez** (viene así): los aparatos de Apple escriben un código de cuatro cifras que sale en la pantalla, y los demás piden permiso en ella. **Cualquiera de casa**: cualquier aparato de tu red envía sin preguntar. **Con contraseña**: los aparatos de Apple usan una contraseña que eliges tú.
- **Para expertos**: certificados propios, depuración (ADB) y root. Tienen su explicación en la sección [Avanzado](README.md#avanzado).

Con Home o Cupertino, después sale **La casa en el inicio**: conecta tu Home Assistant para ver y manejar tus luces y aparatos. Y lo que enciendas y necesite algo más te lo pregunta también: dónde está tu Home Assistant (lo busca en tu red; si no sale, escribe la dirección, por ejemplo `homeassistant.local:8123`), el servidor de música del altavoz de casa, cómo emparejar el móvil y qué funciona con las apps de Google.

**Tu privacidad.** El **Micrófono**, la **Cámara** y **Ayuda a mejorar Home**: si quieres, la pantalla cuenta una vez al día cómo está configurada. Viene activado, es anónimo y puedes desactivarlo ahí mismo. En **Más opciones** ves qué se envía y qué no se envía nunca.

**Todo listo para empezar.** Repasa lo que se va a poner. Toca la fila que quieras revisar y, cuando esté bien, pulsa **Empezar a usarla**.

La pantalla va diciendo lo que hace. No la apagues ni la desenchufes mientras tanto. Si algo no sale, lo enseña y lo demás queda puesto. No hace falta reiniciar, salvo si cambias la MAC del aparato.

Ayuda, Monitor, Voz, el Panel web y las demás opcionales se desinstalan después como cualquier app.

## Dónde se cambia después

Casi todo se cambia en **Configurar Home**: lo que tiene puesto la pantalla, en tres tarjetas: **Pantalla**, **Funciones** y **Aparato**. Toca lo que quieras y cámbialo: se guarda al volver atrás. Con **Deshacer** queda como estaba. Se abre:

- En **Ajustes**, en **Configurar Home**, en la primera página.
- En el launcher, con el botón **Configurar Home** del menú de arriba (Home) o del centro de control (Cupertino).
- Con su icono, entre las apps.

![Configurar Home: toca lo que quieras cambiar](../imagenes/capturas/es/configurar-home.webp)

| Qué | Dónde, además de Configurar Home |
| --- | --- |
| Android, Home o Cupertino | **Modo de pantalla**: en el menú de arriba (Home), en el centro de control (Cupertino) o, con Android, en los ajustes rápidos. También en el [Panel web](panel-web.md) |
| Idioma | Ajustes → Sistema → Idiomas |
| Tamaño de la letra | Ajustes → Pantalla → Tamaño de la fuente |
| Wi-Fi | Ajustes → Redes e Internet, o en el menú de arriba del launcher |
| Nombre | Ajustes → Información del dispositivo → Nombre del dispositivo |
| Lo del reposo | App Ambiente |
| La voz | App Voz |
| Proyectar | App Proyectar |
| Gestos o botones | Ajustes → Sistema → Gestos → Navegación del sistema |
| Quitar o volver a poner una app | Actualizaciones → Mis apps de Home |
| Ayuda a mejorar Home | App Actualizaciones → Ajustes |
