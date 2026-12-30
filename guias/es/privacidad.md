# Tu privacidad

Home no lleva apps del operador ni nada que mande tus datos a nadie. Aquí tienes cómo controlar el micrófono y la cámara, y todo lo que puede salir de la pantalla: adónde y cuándo.

## Micrófono y cámara

Se eligen en el asistente, en **Tu privacidad**. Para cambiarlo después:

- El micrófono, con **Micrófono** en el menú de arriba del launcher o en el centro de control, en los ajustes rápidos de Android o en el [Panel web](panel-web.md).
- Los dos, en los ajustes rápidos de Android, en el Panel web, en **Configurar Home → Privacidad** o en **Ajustes → Seguridad y privacidad → Controles de privacidad**: **Acceso al micrófono** y **Acceso a la cámara**.

![En el inicio, de arriba sale el menú de Home: Wi-Fi, Bluetooth, micrófono, No molestar y más](../imagenes/capturas/es/menu-de-arriba.webp)

Con el acceso desactivado, ninguna app puede usarlos, aunque tenga permiso.

Mientras una app usa el micrófono o la cámara, el menú de arriba del launcher dice qué app es. Android enseñaría además un punto de color en una esquina; Home lo trae quitado, porque con «Oye, Home» encendido estaría siempre.

## Lo que sale de la pantalla

| Qué | Adónde | Cuándo |
| --- | --- | --- |
| Buscar actualizaciones | Al servidor de Home | Cuando busca, según la búsqueda automática, o al pulsar **Buscar ahora** |
| Bajar una versión de Home | Al servidor de Home, que la cuenta y te lleva a GitHub, de donde se baja | Solo cuando la descargas |
| Poner al día las apps de Home | Igual que una versión de Home | Solas tras cada búsqueda, si **Actualizar solas** está encendido, como viene de serie |
| Aviso de versión nueva en el faldón | Al servidor de Home | Con el faldón encendido; viene activado y se apaga en Ambiente |
| Ayuda a mejorar Home | Al servidor de Home | Una vez al día y tras cada actualización, de forma anónima; viene activado y puedes desactivarlo |
| Contar un problema | Al servidor de Home | Al pulsar **Enviar** y, mientras el reporte siga abierto, cada 6 horas para ver si hay respuesta |
| El tiempo y la búsqueda de ciudades | Open-Meteo | Con Ambiente, al elegir tu ciudad y al preguntarle el tiempo a Voz |
| El radar de lluvia | RainViewer | Con el aviso de lluvia activado |
| Los aviones | adsb.lol, adsb.fi, adsbdb.com y planespotters.net | Con el aviso de aviones activado |
| Las noticias | Los medios que elijas | Con los titulares o el boletín activados |
| Los fondos y el mapa | GitHub, donde se publica Home | Los fondos, una vez al bajar el paquete; del mapa, solo los trozos de tu zona |
| Las voces y el reconocimiento de Voz | Al servidor de Home | Al bajarlos, si usas Voz |
| Snapcast y droidVNC-NG | GitHub, donde los publica su autor | Al encenderlos en Extras |

A esos servicios solo les llega lo que necesitan: la ciudad o la zona que miras, nunca quién eres. Ninguno lleva cuenta ni clave.

## Lo que se queda en casa

- **Proyectar** va por tu red de casa o directamente de un aparato a otro. Lo que envías no pasa por Internet, salvo los vídeos que mandas desde el reproductor de un iPhone, un iPad o un Mac: esos los baja la pantalla por su cuenta.
- **Monitor** no usa Internet: lo que enseña no sale de la pantalla.
- El **panel de Home Assistant** habla solo con tu Home Assistant. Fully Kiosk se baja de su web una vez, al instalarlo.

## Al buscar actualizaciones

Cada vez que busca, la pantalla dice qué versión de Home tiene. Con «Ayuda a mejorar Home» activado, además se cuenta una vez al día, para saber cuántas pantallas hay en cada versión. No lleva nada que la identifique, ni tuyo, y la dirección IP no se guarda.

Todo lo demás de [«Ayuda a mejorar Home»](busqueda-y-ayudar.md) es opcional: viene activado y puedes desactivarlo cuando quieras.
