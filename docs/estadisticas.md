# Estadísticas de Home

Para saber cuántas pantallas usan Home, en qué versión y si las actualizaciones salen bien. Los recuentos no llevan
nada que identifique a nadie. Aparte van dos cosas que solo existen si la persona quiere: lo que escribe en un reporte
(apartado 4) y el código de una versión de pruebas (apartado 6).

## 1. Recuento por versión (con la búsqueda de actualizaciones)

Desde la 2.1, para buscar actualizaciones la app Actualizaciones pregunta a la dirección de Home
(`/v1/ota/rg3205w.json`) diciendo solo su versión, y el servidor contesta qué paquete toca. Cada cuánto busca sola se
elige en Actualizaciones → Ajustes: cada 6 horas, cada día (de serie), cada semana o nunca. La primera búsqueda sola de
cada día lleva además `diaria=1` (solo si «Ayuda a mejorar Home» está activado; si no, la búsqueda no lleva nada para contar), y el servidor suma uno a esa versión en ese día: ese es el recuento. Las búsquedas a
mano no cuentan. Por eso, una pantalla que busca cada semana suma aquí un día por semana, y con «Nunca», ninguno. Eso no
cambia el envío del apartado 2: con «Ayuda a mejorar Home» activado sale una vez al día aunque la búsqueda esté en
«Nunca». La búsqueda no lleva identificador (salvo en una versión de pruebas, apartado 6) y la IP no se guarda. Los
paquetes siguen saliendo de las Releases de GitHub, firmados; la descarga pasa antes por la dirección de Home, que la
cuenta (apartado 5).

Las pantallas con la 2.0 siguen leyendo `rg3205w.json` de las Releases de GitHub, y para ellas el recuento son las
descargas diarias de ese archivo que cuenta GitHub. Las descargas de la ROM y de las actualizaciones se cuentan igual.

## 2. «Ayuda a mejorar Home» (activado de serie)

Viene activado de serie, con la casilla marcada y a la vista en el primer arranque, y se desactiva cuando se quiera allí
mismo o en Actualizaciones → Ajustes. En una pantalla que se actualiza desde una versión anterior no se toca lo que la
persona ya hubiera elegido: sin elección, queda apagado. Allí, «Ver lo que se envía» enseña, en palabras, todos los datos que lleva el mensaje.

| Qué | Cuándo |
|---|---|
| Versión y número de compilación de Home | Una vez al día |
| Modo: `panel` si el inicio es Fully Kiosk, `altavoz` si está puesta la app de Snapcast y `tablet` en los demás casos. Idioma, y gestos o botones | Una vez al día |
| Funciones en uso: Salvapantallas, Proyectar (desde qué, en las últimas 24 horas), Bluetooth, root | Una vez al día |
| Resultado de una actualización (de qué versión a cuál, completa o incremental y, si falla, el motivo) | Al arrancar después de instalarla o, si falla antes de instalarse, en ese momento |

No se envían los fallos por falta de red, ni las instalaciones hechas a mano desde un archivo. Lo que no sale por no
haber red se guarda en la pantalla y se envía cuando la hay.

No se envía cómo se instaló, aunque el formato lo admite, ni datos de estabilidad (cierres de las apps de Home,
reinicios inesperados, tiempo de arranque, temperatura máxima, fallos de Bluetooth y Wi-Fi), que el formato 2 rechaza.
Si una versión empieza a enviar algo más, se dirá aquí y en sus novedades.

No hay identificador de la pantalla: cada envío solo suma uno a un contador por día y valor, y no se guarda nada que
identifique a la persona, por eso no hay nada que borrar. Al desactivarlo, la pantalla deja de enviar. Para no contar
dos veces, la pantalla apunta en local que ya ha enviado hoy; esa marca no sale de la pantalla. Las pantallas que
hicieron envíos con identificador con la app anterior lo conservan solo para poder borrar lo suyo del servidor si
apagan la opción; lo que ya había con identificador se borra a los 90 días como mucho.

## 3. Instaladores

El de Windows trae marcada, desde su primera pantalla, la casilla «Contar esta instalación». Se puede desmarcar antes de
empezar. Si está marcada, envía cuando la instalación termina bien y cuando algo falla, sea la descarga, el driver, el
desbloqueo o la instalación. Solo lleva: si salió bien o en qué paso falló, la versión del instalador, la versión de
Home, el camino y la duración. Sin identificador y sin nada del ordenador.

El de la Raspberry Pi no tiene casilla: cuenta de serie y se apaga con `MH_CONTAR=0` en `/etc/default/mh-fake`. Cuando
termina de entregar la actualización a una Askey envía una vez la versión del instalador, la versión de Home, el camino
y `resultado` `entregada`, porque no puede saber si después se instaló. Para no contar dos veces la misma, la Raspberry
guarda en su tarjeta la huella SHA-256 de la MAC de cada Askey atendida (`/var/lib/mh-fake/contados.json`); esa huella
no se envía.

El de Windows, si el servidor lo anuncia en su lista de versiones (`"acepta"`), añade dos cosas: en un fallo, su clase
(`motivo`: el USB se ha cortado, falta espacio…), y, si se cierra sin llegar a instalar, hasta qué paso se llegó
(`resultado` `abandono`), para saber dónde se atasca la gente. Abrir el instalador y cerrarlo enseguida sin hacer nada
no se cuenta.

Para saber qué versiones de Home hay, el instalador de Windows (desde su 2.1) pregunta a la dirección de Home
(`/v1/instalar/rg3205w.json`) sin enviar nada: esa consulta no se cuenta ni se guarda. El servidor saca la lista de las
Releases de la ROM, y el zip sigue saliendo de ellas, pasando por la dirección de Home (apartado 5); el instalador
comprueba su huella SHA256 antes de usarlo.

### Informe de un fallo (solo si se pide)

Aparte de la casilla, y nunca automático. Si algo falla, el instalador ofrece «Enviar informe del fallo»: enseña el
registro exacto que se enviaría y solo lo envía si la persona pulsa «Enviar informe». Antes de enseñarlo lo limpia (sin
número de serie de la Askey, usuario ni nombre del PC, y sin direcciones de correo, IP o MAC) y se queda con el final,
que es donde está el fallo. La recogida vuelve a quitar correos, IP, MAC, tokens, contraseñas, nombres de la red
de casa, el usuario del ordenador y direcciones para entrar en casa desde fuera por si se escapara alguno. Devuelve un código
(`H-7K3Q2M`) para ponerlo en una incidencia de GitHub. Se borra a los 90 días.

## 4. App Ayuda (reportes que escribe la persona)

Desde la app Ayuda se puede contar un problema: se elige de qué es (Bluetooth, Wi-Fi, Salvapantallas…), se escribe y,
si se quiere, se añade el registro del sistema, que la app enseña entero antes de enviarlo. No se envía ningún reporte
ni mensaje solo. Va siempre con la versión de Home y su número de compilación, y
sin identificador de la pantalla; la pantalla y luego el servidor quitan correos, IP, MAC, tokens y direcciones para
entrar en casa desde fuera (las de DNS dinámico, Nabu Casa o túneles) de lo que se escriba o se adjunte.

Al enviarlo, la app recibe un código (`H-7K3Q2M`) y una clave que solo tiene ella. Con los dos enseña en qué estado
está el reporte y la respuesta de quien mantiene Home, y la persona lo borra cuando quiera, con todos sus mensajes: sin
la clave, el servidor no da ni el estado. Se borra solo a
los 90 días de su último cambio.

Mientras no esté cerrado, la persona puede seguir escribiendo en él, como en un chat: hasta 1000 caracteres por mensaje,
20 al día y 200 en total. Cada mensaje se limpia igual que el reporte, en la pantalla y en el servidor, y es lo único de
todo esto que se guarda con su hora, para enseñar la conversación en orden.

Lo único que sale sin tocar nada es la pregunta de si hay respuesta: mientras quede algún reporte pendiente (recibido,
en revisión, o arreglado con un mensaje sin contestar), la app lo mira cada 6 horas enviando el código y la clave de
cada uno. Cuando no queda ninguno, deja de preguntar.

## 5. Descargas

Para que las cuentas no dependan de GitHub, el instalador de Windows y la app Actualizaciones (las dos desde su 2.1) bajan
los paquetes de Home por una puerta de la dirección de Home: `/v1/descarga/rg3205w/{versión}/{archivo}`. El servidor
suma uno a ese archivo y esa versión en ese día, según venga del instalador o de la app, y manda a la Release de GitHub,
de donde sigue saliendo el archivo, firmado y con su huella. No se guarda nada más.

- En el instalador de Windows solo cuenta si «Contar esta instalación» está marcada. Desmarcada, el instalador pide
  `contar=0` y la puerta solo hace de paso hacia GitHub.
- En las apps de Home solo cuenta con «Ayuda a mejorar Home» activado. Apagado, piden `contar=0`, como el instalador.
- La Raspberry Pi baja la actualización por la misma puerta con `origen=pi`. Hasta la 2.2 de su instalador cuenta siempre,
  también con `MH_CONTAR=0`.
- Una descarga que sigue por donde se cortó no cuenta otra vez, ni las lecturas del final del paquete que hace la app
  para comprobar la firma antes de bajarlo.
- Las apps de Home que se actualizan solas, sin esperar a una OTA (Salvapantallas, Proyectar…), bajan igual por la
  puerta, desde la Release `apps`: se cuenta cuántas veces se baja cada APK, nada más. La lista de apps
  (`/v1/apps/rg3205w.json`) la pide Actualizaciones después de buscar la OTA, sin enviar nada, y esa consulta no se
  cuenta.
- Los modelos de voz de la app Voz bajan igual por la puerta, con `origen=voz`: solo pasan los de su lista, y se cuenta
  cuántas veces se baja cada uno, nada más. Los de `voz-1` salen de su Release de la ROM; las voces de `voz-2` las entrega
  el propio servidor, que comprueba antes que el archivo tiene el tamaño y la huella de su lista.
- Las descargas directas desde GitHub (la web, las pantallas con la 2.0 y los instaladores 2.0) salen de los contadores
  de GitHub, restando lo que ha pasado por la puerta.

## 6. Versión de pruebas (solo con un código)

Quien recibe un código para probar una versión antes de que salga y lo escribe en Actualizaciones → Ajustes sí queda
señalado ante el servidor, porque hay que saber a qué pantalla darle esa versión y cuándo devolverla a la pública. Se
guarda:

- Del código: su huella, sus últimos caracteres, el nombre que le puso quien mantiene Home para saber a quién se lo dio,
  la versión, y cuándo se creó y caduca. Se borra 90 días después de caducar, cuando ya no lo usa ninguna pantalla.
- De la pantalla que lo usa: la huella de su clave, y el día y la hora en que usó el código, preguntó por última vez,
  bajó la versión, la instaló y volvió a la pública, con la fecha del sistema que tiene puesto. Se borra a los 90 días
  de volver a la pública o, si no llegó a bajarla, a los 90 días de la última consulta. Si la bajó y no ha vuelto, se
  conserva hasta que vuelva.
- De los intentos: para que nadie pruebe códigos al azar, una huella de la dirección IP hecha con una clave que solo
  tiene el servidor (de una IPv6, solo su bloque /48), con la hora. No se puede leer la dirección a partir de ella sin
  esa clave. Se borra pasados 2 días.

## Lo que no se recoge nunca

Nombre del aparato, nombre de la red Wi-Fi, MAC, número de serie, ubicación, la ciudad del tiempo, la dirección de
Home Assistant, la lista de apps instaladas ni nada de lo que se escribe fuera de un reporte. De las apps que no son de
Home solo se mira si el inicio es Fully Kiosk y si está Snapcast, para saber el modo (apartado 2).

La dirección IP no se guarda: el servidor la ve al recibir el envío, como cualquier servidor, pero no la escribe en la
base de datos, y los registros no la incluyen. La única excepción es escribir un código de una versión de pruebas, que
deja durante 2 días una huella de la dirección, no la dirección (apartado 6).

En llano: las descargas se cuentan en el servidor, sin guardar quién descarga. Para frenar abusos, el servidor limita los envíos por origen con un contador que caduca al minuto y, en los informes y los reportes, otro que dura como mucho ese día y solo está en la memoria del servidor. Ninguno se guarda en la base de datos.

## Quién más interviene

- Cloudflare lleva el servidor y la base de datos, así que por él pasa todo lo de esta página.
- GitHub ve la dirección IP de quien baja un paquete, una app o un modelo de `voz-1`, porque el archivo sale de allí.
- Quien mantiene Home puede recibir un aviso en su móvil: por Telegram, un resumen del día con cuántas actualizaciones e
  instalaciones fallaron y cuántos informes y reportes han llegado, y, por otro servicio de avisos, el código de un
  reporte que tiene un mensaje nuevo. Nunca el texto de un reporte, de un mensaje ni de un registro.

## Dónde se guarda y cuánto tiempo

En Cloudflare (Workers y una base de datos D1). Los días van sin hora, menos en los mensajes de un reporte (apartado 4)
y en las versiones de pruebas (apartado 6). «Ayuda a mejorar Home» solo guarda contadores
por día y valor (cuántas pantallas en cada versión, en cada modo…), sin identificador y para siempre. Lo que enviaron
las pantallas con la app anterior, con identificador, se borra a los 90 días como mucho y mientras tanto se resume igual.
Los resultados de las instalaciones y las descargas no llevan identificador y se conservan. Los informes de fallos se borran a los 90 días, y los reportes con sus mensajes, a los 90 días de su último cambio.

Lo que se borra desaparece de la base de datos al momento. Cloudflare guarda además un historial para poder deshacer un
error, que no se puede apagar: 7 días con el plan gratuito y 30 con el de pago. Pasado ese tiempo, tampoco está ahí.

Las cifras solo las ve quien mantiene Home, en un panel privado protegido con Cloudflare Access.

## Seguridad

- Solo por https: una consulta que llega por http se manda a https sin contestarla, y un envío por http se rechaza. Con
  TLS 1.0 o 1.1 tampoco se sirve nada. Todas las respuestas llevan HSTS.
- Cada envío tiene que ajustarse exactamente al formato de abajo: un campo de más, un valor fuera de lista o una versión
  de Home que no se haya publicado, y se rechaza. Una versión vale en cuanto su Release sale publicada (el servidor lo
  mira en GitHub como mucho cada 5 minutos), sin esperar a la tarea diaria.
- Límite de envíos por origen (por IP, o por su bloque /64 si es IPv6), tamaño máximo de 4 KB (32 KB los informes de
  fallos y los reportes) y consultas a la base de datos siempre con parámetros.
- Topes al día entre todos, contra envíos inventados: 300 informes de fallos, 300 reportes, 500 mensajes en los reportes
  (20 por reporte), 2500 envíos de «Ayuda a mejorar Home», 1000 instalaciones y 1500 resultados de actualizaciones, de
  ellos 300 fallidos; y como mucho 5000 descargas y 10 000 búsquedas diarias contadas (las demás pasan igual, sin
  contarse). Sumados, no gastan las escrituras que la base de datos admite en un día. Cada origen tiene además su
  propio tope al día (10 reportes, 10 informes, 10 fallos de actualización, 40 mensajes…), para que uno que insista no deje
  sin sitio a los demás.
- Cuando un envío se rechaza por un límite, la respuesta (429) dice en `Retry-After` cuántos segundos faltan para poder
  repetirlo: hasta el minuto siguiente, o hasta las 00:00 UTC si es un tope del día.
- El panel enseña los registros y lo que escribe la persona como texto, nunca como HTML. Contestar un reporte o cambiar
  qué versión se ofrece solo se puede desde el propio panel.
- Desde el panel se puede parar la actualización, fijarla en una versión anterior o retirar una versión del instalador, por
  si una sale mal. Vale en menos de dos minutos y nunca obliga a una pantalla a instalar nada. Lo retirado del instalador
  tampoco pasa por la puerta. Si la base de datos falla, el servidor sigue con la última orden que conocía: un fallo no
  vuelve a ofrecer lo que está parado.
- La clave para borrar un reporte no se guarda: solo su huella SHA-256.
- La puerta de descarga solo deja pasar un archivo que está en la lista de versiones, en el JSON de actualizaciones o
  en la lista de apps que da el propio servidor, y solo manda a su Release de la ROM. De la lista de apps se quita
  cualquier entrada que no cumpla (paquete de Home, huellas, y la dirección justo la de su APK en la Release `apps`);
  la app Actualizaciones además solo instala un APK firmado con la misma clave que la app que ya tiene. Cuenta solo versiones publicadas (los borradores no
  cuentan), con el mismo límite por origen, y cuente o no, la respuesta es siempre la misma redirección.
- El JSON de actualizaciones solo se da si es de verdad el de ese aparato y solo con direcciones de la puerta: si un
  paquete no está en una Release de la ROM, se quita, y si es el completo, no se da JSON. Se guarda en el servidor para
  no descargarlo de GitHub en cada consulta, y una copia en la memoria del servidor lo sigue dando aunque falle la base
  de datos.
- La lista de versiones para los instaladores solo lleva Releases publicadas de la ROM con el zip de ese aparato, y solo
  direcciones de descarga de esas Releases. Se guarda en el servidor y se pregunta a GitHub, como mucho cada 5 minutos,
  si ha cambiado. El instalador solo acepta nombres sin rutas y direcciones https, y comprueba la huella del zip.
- Si la tarea diaria falla (GitHub, el borrado o las listas que se dan a las pantallas y a los instaladores), quien mantiene
  Home recibe un aviso. Si el token de GitHub deja de valer, el servidor sigue leyendo sin él lo que es público.
- El panel no responde sin un token de Cloudflare Access válido, que comprueba él mismo (firma, destinatario, caducidad y
  que el correo esté en su lista), y va con una política de contenido estricta. El modo de pruebas sin Access solo funciona en el propio ordenador.
- Ni el servidor ni el panel tienen direcciones de vista previa por versión: solo responden en su dirección de siempre.

## Formato

Envíos `POST` con `Content-Type: application/json` a `https://home-rom.home1286.workers.dev`, la misma que desde la 2.1
dice qué actualización toca. Todos van con `"v": 1`, salvo la consulta del estado de los reportes y los envíos de «Ayuda a mejorar Home» (`/v1/pantalla` y `/v1/actualizacion`), que van con `"v": 2` y sin identificador. El servidor sigue aceptando el `"v": 1` con `"id"` de las pantallas con la app anterior, y descarta el `"id"` al validarlo.
Los campos opcionales se pueden omitir.

```json
// /v1/pantalla (formato 2: sin identificador)
{ "v": 2, "version": "3.0", "compilacion": "202612090847",
  "modo": "panel", "idioma": "es", "navegacion": "gestos",
  "funciones": { "salvapantallas": true, "proyectar": ["apple"], "bluetooth": true, "root": false } }
// Opcional que el formato 2 admite y la app todavía no envía:
//   "instalado_por": "cable"
// El formato 1, de la app anterior, además llevaba "id" y admitía "estabilidad" y "fallos"; el servidor ya no los guarda

// /v1/actualizacion
{ "v": 2, "desde": "2.9", "hasta": "3.0", "tipo": "incremental", "resultado": "fallo", "motivo": "sin_sitio" }

// /v1/instalacion
{ "v": 1, "camino": "cable", "instalador": "2.1", "home": "2.1", "resultado": "fallo", "paso": "grabar_system", "duracion_s": 812 }
// Si la lista de versiones trae "acepta": ["abandono", "motivo"]: el motivo, solo en un fallo; el abandono, con su paso
{ "v": 1, "camino": "cable", "instalador": "2.1", "home": "2.1", "resultado": "fallo", "paso": "grabar_system", "motivo": "usb", "duracion_s": 812 }
{ "v": 1, "camino": "cable", "instalador": "2.1", "home": "2.1", "resultado": "abandono", "paso": "sin_driver", "duracion_s": 1260 }
// La Raspberry Pi, si "acepta" trae "entregada"
{ "v": 1, "camino": "inalambrico", "instalador": "2.2", "home": "3.0", "resultado": "entregada" }

// /v1/borrar
{ "v": 1, "id": "…" }

// GET /v1/ota/rg3205w.json?version=2.1&diaria=1   (responde el JSON de actualizaciones; «diaria=1» solo en la
//                                                   búsqueda diaria, que es la que cuenta)

// GET /v1/instalar/rg3205w.json   (responde la lista de versiones para los instaladores; no cuenta nada)
{ "v": 1, "dispositivo": "rg3205w", "acepta": ["abandono", "motivo", "entregada"], "versiones": [ { "numero": "2.0", "fecha": "2026-10-31T18:29:46Z",
  "notas": "…", "previa": false, "zip": "Home-2.0-RG3205W.zip",
  "url": "https://github.com/daniel1286/home-rom-rg3205w/releases/download/2.0/Home-2.0-RG3205W.zip",
  "tamano": 1242161914, "sums": "…/SHA256SUMS", "huella": "<SHA256 del zip>" } ] }

// GET /v1/apps/rg3205w.json   (responde la lista de apps sueltas para Actualizaciones; no cuenta nada. Si no hay
//                              Release «apps», la lista va vacía)
{ "v": 1, "dispositivo": "rg3205w", "apps": [ { "paquete": "org.home.salvapantallas", "nombre": "Salvapantallas",
  "version": "2.1.1", "codigo": 26112514, "tamano": 8123456, "sha256": "<SHA256 del APK>",
  "certificado": "<SHA256 del certificado que lo firma>", "rom_minima": "2.1", "notas": { "es": "…" },
  "url": "https://home-rom.home1286.workers.dev/v1/descarga/rg3205w/apps/Salvapantallas-26112514.apk?origen=app" } ] }

// GET /v1/descarga/rg3205w/2.0/Home-2.0-RG3205W.zip?origen=instalador   (responde 302 a la Release de GitHub;
//     con «&contar=0» no cuenta. La lista de /v1/instalar, el JSON de /v1/ota y la lista de /v1/apps ya traen estas
//     direcciones; la etiqueta «apps» solo vale para sus APK y con «origen=app», y los modelos de voz
//     (/v1/descarga/rg3205w/voz-1/vosk-model-small-es-0.42.zip) solo con «origen=voz». Las voces de «voz-2» no
//     redirigen: el servidor contesta 200 o, con «Range», 206)

// /v1/reporte (responde 201 con { "codigo": "H-7K3Q2M", "clave": "<32 caracteres hexadecimales>" })
{ "v": 1, "version": "2.1", "compilacion": "202611120846", "zona": "bluetooth",
  "descripcion": "El altavoz se corta cada pocos minutos", "registro": "…" }

// /v1/reporte/estado (responde 200 con { "estados": { "H-7K3Q2M": { "estado": "arreglado", "nota": "…",
//                     "arreglado_en": "2.2", "actualizado": "2026-11-20", "mensajes": [ { "n": 1, "autor": "home",
//                     "texto": "…", "cuando": "2026-11-20T18:04:11Z" } ] } } }; los borrados no salen)
{ "v": 2, "reportes": [{ "codigo": "H-7K3Q2M", "clave": "<la que recibió la app>" }] }

// /v1/reporte/mensaje (la persona contesta; responde 201 con { "ok": true, "cuando": "2026-11-20T18:04:11Z" })
{ "v": 1, "codigo": "H-7K3Q2M", "clave": "<la que recibió la app>", "texto": "Sigue pasando" }

// /v1/reporte/borrar (responde 204 siempre)
{ "v": 1, "codigo": "H-7K3Q2M", "clave": "<la que recibió la app>" }

// /v1/informe (responde 201 con { "codigo": "H-7K3Q2M" })
{ "v": 1, "camino": "cable", "instalador": "2.1", "home": "2.1", "paso": "grabar_system",
  "registro": "== Home 2.1 · Askey askey · …\n> fastboot flash system system.img\n…" }

// /v1/privada/canjear (responde 201 con { "testigo": "<64 caracteres hexadecimales>", "version": "…", "caduca": … }, o
//                      403 si el código no vale, sin decir por qué)
{ "v": 1, "dispositivo": "rg3205w", "codigo": "P-XXXX-XXXX-XXXX" }
```

Con un testigo, la búsqueda de siempre (`/v1/ota/…`) y la descarga (`/v1/privada/descarga/…`) llevan dos cabeceras:
`X-Home-Canal`, el testigo, y `X-Home-Fecha`, la fecha del sistema instalado.

`/ha/` y `/ha/vuelta` solo dan una frase. Son las direcciones con las que una app de Home se presenta al entrar en Home
Assistant: el código de entrada lo recoge la pantalla, y el servidor ni lo usa ni lo guarda.

| Campo | Valores |
|---|---|
| `id` | UUID v4 al azar |
| `modo` | `panel`, `altavoz`, `tablet` |
| `idioma` | `es`, `ca`, `eu`, `gl`, `pt`, `en` |
| `navegacion` | `gestos`, `botones` |
| `instalado_por` | `cable`, `inalambrico`, `ota` |
| `proyectar` | `apple`, `windows`, `android`, `dlna` |
| `cierres` | por app: `salvapantallas`, `proyectar`, `actualizaciones`, `asistente` |
| `motivo` (actualización) | `sin_red`, `sin_sitio`, `archivo`, `danado`, `firma`, `otro_aparato`, `antigua`, `otra_base`, `preparar`, `instalar` |
| `motivo` (instalación) | `usb`, `ocupado`, `bloqueada`, `tamano`, `herramientas`, `aparato`, `fastboot`, `desconectada`, `no_responde`, `tiempo`, `espacio`, `red`, `danado`, `paquete`, `driver`, `sin_permiso`, `conectar`, `otro` |
| `resultado` (instalación) | `ok`, `fallo` (con `paso`), `abandono` (con `paso`), `entregada` (solo la Raspberry Pi) |
| `paso` | nombre del paso del instalador, en minúsculas y con guiones bajos. El de Windows usa, en un fallo: `herramientas`, `descargar`, `comprobar_zip`, `descomprimir`, `comprobar_imagenes` (descarga), `controladores` (driver), `desbloquear`, y `verificar_imagenes`, `conectar`, `bloqueada`, `grabar_boot`, `grabar_recovery`, `grabar_vendor`, `grabar_system`, `grabar_splash`, `formatear_cache`, `formatear_userdata` (instalación). En un abandono: `descargar`, `conectar`, `usb_desconocido`, `sin_driver`, `edl`, `no_valido`, `bloqueada`, `instalar` |
| `registro` | texto del registro ya limpio, hasta 12 000 caracteres, sin caracteres de control salvo saltos de línea y tabuladores |
| `zona` | `sistema`, `pantalla`, `sonido`, `bluetooth`, `wifi`, `home_assistant`, `salvapantallas`, `proyectar`, `actualizaciones`, `asistente`, `otra` |
| `descripcion` | lo que escribe la persona, hasta 2000 caracteres |
| `texto` (mensaje) | lo que escribe la persona, hasta 1000 caracteres |
| `estado` | `recibido`, `revisando`, `arreglado`, `cerrado` |
| `reportes` | de 1 a 50, cada uno con su `codigo` (`H-` + 6 caracteres, sin I, L, O, 0 ni 1; sin repetir) y su `clave` |
| `origen` | `instalador`, `app`, `pi`, `voz` |
