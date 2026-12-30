# Primeiros pasos

A primeira vez que se acende, Home abre un asistente que deixa a pantalla lista nuns minutos. Fai unha pregunta por pantalla, en catro partes: o básico, a túa pantalla, a voz e os extras. Aquí tes que pregunta cada unha, que convén escoller e onde se cambia despois.

## Antes de comezar

- A pantalla ten que estar enchufada. Non ten batería: se se desenchufa, apágase.
- Ten a man o contrasinal da túa wifi.
- Se a vas usar como panel de Home Assistant ou como altofalante da casa, deixa acendido o teu servidor: o asistente búscao na rede.

Arriba ves en que parte estás e, abaixo, **Atrás** e **Seguinte**. Coa wifi conectada sae tamén **Usar o recomendado**, que te leva ao repaso final con todo escollido. O que case ninguén precisa vai pregado en **Máis opcións**, dentro de cada pregunta. Case nada se aplica ata o final, así que podes ir e volver sen medo.

## O básico

**Idioma.** «En que lingua che falo?». O asistente cambia ao momento e a pantalla queda nese idioma. En **Máis opcións**, o fuso horario (Península e Baleares, Canarias, Ceuta e Melilla ou Portugal), se a hora se colle de Internet, o formato de 24 horas e a túa cidade, de onde saen o tempo, o sol, a choiva e os avións.

**Wifi.** Escolle a túa rede, escribe o contrasinal e toca **Conectar**. Se non aparece, toca **Buscar de novo**. Podes seguir con **Seguir sen wifi**, pero sen conexión non se pode instalar o panel de Home Assistant nin poñer a hora automática. En **Máis opcións** está o **Nome da pantalla**: como se chamará na túa rede, por Bluetooth e ao proxectar. Se tes máis dunha na casa, ponlle o nome da habitación: Salón, Cociña, Entrada… Aí están tamén a IP fixa e o enderezo MAC, que teñen a súa guía: [IP fixa, MAC e certificados](red-y-certificados.md).

**Buscando actualizacións.** Coa wifi conectada, o asistente mira se hai unha versión nova de Home. Se está ao día, dio e segue só. Se hai unha nova, ensínache o que trae: **Actualizar agora** báixaa e instálaa, a pantalla reiníciase soa e o asistente segue onde estabas; **Máis tarde** segue o asistente e déixaa esperando en Actualizacións. Sen conexión, segue só. As apps de Home póñense ao día soas.

**Letra.** Pequena, Normal ou Grande. Vén en Normal. Ao tocar un, toda a pantalla cambia para que vexas como queda. Vale para todas as apps de Home, Ambiente incluído. En **Máis opcións** agrándase tamén Configuración, o teclado e as apps que instales, por se se che quedan pequenos.

## A túa pantalla

**Como queres ver a pantalla?** Escolle unha das tres:

| Opción | Como é |
| --- | --- |
| **Android** (modo normal) | O inicio de LineageOS, co aspecto de Home, como unha tableta. Cando ninguén a usa, pode saír Ambiente |
| **Home** (modo launcher) | A hora grande, o tempo e as noticias; as apps, no caixón. Cando ninguén a usa, segue igual |
| **Cupertino** (modo launcher) | A hora, o tempo, o calendario e a casa en tarxetas. Cando ninguén a usa, sae unha esfera a pantalla completa |

![As tres formas de usar a pantalla: Android, Home e Cupertino](../imagenes/capturas/gl/modo-de-pantalla.webp)

Home e Cupertino son o launcher de Home, cada un co seu aspecto. Están explicados en [O inicio de Home](inicio-de-home.md). Cámbiase cando queiras en **Modo de pantalla**. En **Máis opcións** escolles como te moves pola pantalla: con **Botóns**, á vista abaixo nas apps (vén así), ou con **Xestos**. Cambia ao momento. Está explicado en [Moverte por Home](moverte-por-home.md).

Debaixo, en **Claro ou escuro**, escolles se se ve **Claro**, **Escuro** ou **Automático**, que se pon escuro pola noite, á vez que a noite de Ambiente. Cupertino vén en claro e Home, en escuro. Vale tamén para Configuración e as demais apps.

**Que se ve cando ninguén a usa?** O que sae cando leva un tempo sen que ninguén a toque. Ao tocala, volve o de sempre. As opcións dependen do que escolliches arriba:

- Con Android ou con Home: **Hora e tempo**, sobre un fondo en vídeo; **Hora e tempo, en quieto**, sobre unha foto que non se move, que é o que menos gasta; ou **Lareira**.
- Con Cupertino: **As súas esferas**. Cámbianse no propio inicio.

En **Máis opcións**: con Android, despois de canto tempo sae; con Android ou con Home, **Como se ve**, para escoller o fondo e o que amosa; **Apagar a pantalla de todo**, se prefires que non quede nada aceso; **Atenuar a pantalla despois de** (de serie, aos 5 minutos sen tocala baixa o brillo; ao tocala volve) e **Brillo ao atenuarse**; e **A noite e o brillo**. Todo isto cámbiase despois na app Ambiente, agás apagar a pantalla de todo, que está en **Configurar Home → Repouso**.

**Que che conta Ambiente?** Sae con Android, se escolliches que saia Ambiente. Escolles a túa cidade e se queres avisos de choiva, de avións, o boletín de novas e o espertador. En **Máis opcións**, o que amosa, as novas, as notificacións, as festas e as túas liñas. Todo se cambia despois na app Ambiente.

## Voz

**Queres falarlle á pantalla?** Escolle quen che contesta. A palabra de activación óese na pantalla, sen Internet.

| Opción | Que fai |
| --- | --- |
| **Non** | Sen asistente de voz |
| **Home** | Alarmas, temporizadores, o tempo ou abrir unha app. Todo na pantalla, sen Internet. O que dis non se garda nin sae da pantalla |
| **Outra app de voz** | Contesta a app doutro asistente, se a tes. O que digas tras a palabra sae da casa. Precisa esa app coa túa conta e as **Apps de Google**, en **Extras** |
| **Home Assistant** | Contesta o teu Home Assistant, dentro da rede da casa |

Con calquera menos **Non**, instálase a app Voz e descárgase o idioma da pantalla. En **Máis opcións**, a **Palabra de activación**, para chamalo sen tocar nada. Tes todo isto en [Voz](voz.md).

## Extras

**Que máis queres que faga?** Acende o que vaias usar: o que deixes apagado nin se instala nin queda funcionando.

| Opción | Para que |
| --- | --- |
| Proxectar | O que se ve e soa no teu iPhone, Mac, Windows ou Android, nesta pantalla. Ao acendelo, en **Recibir de** escolles de que aparellos |
| Altofalante para o teu móbil | A música do móbil soa aquí por Bluetooth |
| Panel web | Manexar a pantalla desde o navegador do móbil ou do ordenador, dentro da casa |
| Apps de Google (microG) | Para apps de Google Play como YouTube ou Netflix. Usa uns 100 MB de memoria mentres funciona |

En **Máis opcións**:

- **Máis apps**: Monitor, [Arcade](arcade.md), Axuda, o **Panel de Home Assistant** (o teu panel a pantalla completa, que se abre só ao acender), o **Altofalante da casa** (soa á vez que o resto de altofalantes, co teu servidor de música), **Manexar a pantalla dende o ordenador**, F-Droid, Aurora Store e, se as queres, **Calendario**, **Gravadora**, **Música** e **Galería**, que se descargan ao escollelas.
- **Quen pode enviar** a Proxectar. **Con código a primeira vez** (vén así): os aparellos de Apple escriben un código de catro cifras que sae na pantalla, e os demais piden permiso nela. **Calquera da casa**: calquera aparello da túa rede envía sen preguntar. **Con contrasinal**: os aparellos de Apple usan un contrasinal que escolles ti.
- **Para expertos**: certificados propios, depuración (ADB) e root. Teñen a súa explicación na sección [Avanzado](README.md#avanzado).

Con Home ou Cupertino, despois sae **A casa no inicio**: conecta o teu Home Assistant para ver e manexar as túas luces e aparellos. E o que acendas e precise algo máis pregúntacho tamén: onde está o teu Home Assistant (búscao na túa rede; se non sae, escribe o enderezo, por exemplo `homeassistant.local:8123`), o servidor de música do altofalante da casa, como emparellar o móbil e que funciona coas apps de Google.

**A túa privacidade.** O **Micrófono**, a **Cámara** e **Axuda a mellorar Home**: se queres, a pantalla conta unha vez ao día como está configurada. Vén activado, é anónimo e podes desactivalo aí mesmo. En **Máis opcións** ves que se envía e que non se envía nunca.

**Todo preparado para comezar.** Repasa o que se vai poñer. Toca a fila que queiras revisar e, cando estea ben, toca **Comezar a usala**.

A pantalla vai dicindo o que fai. Non a apagues nin a desenchufes mentres tanto. Se algo non sae, amósao e o demais queda posto. Non fai falta reiniciar, agás se cambias a MAC do aparello.

Axuda, Monitor, Voz, o Panel web e as demais opcionais pódense desinstalar despois coma calquera app.

## Onde se cambia despois

Case todo se cambia en **Configurar Home**: o que ten posto a pantalla, en tres tarxetas: **Pantalla**, **Funcións** e **Aparello**. Toca o que queiras e cámbiao: gárdase ao volver atrás. Con **Desfacer** queda como estaba. Ábrese:

- En **Configuración**, en **Configurar Home**, na primeira páxina.
- No launcher, co botón **Configurar Home** do menú de arriba (Home) ou do centro de control (Cupertino).
- Coa súa icona, entre as apps.

![Configurar Home: toca o que queiras cambiar](../imagenes/capturas/gl/configurar-home.webp)

| Que | Onde, ademais de Configurar Home |
| --- | --- |
| Android, Home ou Cupertino | **Modo de pantalla**: no menú de arriba (Home), no centro de control (Cupertino) ou, con Android, na configuración rápida. Tamén no [Panel web](panel-web.md) |
| Idioma | Configuración → Sistema → Idiomas |
| Tamaño da letra | Configuración → Pantalla → Tamaño do tipo de letra |
| Wifi | Configuración → Rede e Internet, ou no menú de arriba do launcher |
| Nome | Configuración → Acerca do dispositivo → Nome do dispositivo |
| O do repouso | App Ambiente |
| A voz | App Voz |
| Proxectar | App Proxectar |
| Xestos ou botóns | Configuración → Sistema → Xestos → Navegación do sistema |
| Quitar ou volver poñer unha app | Actualizacións → As miñas apps de Home |
| Axuda a mellorar Home | App Actualizacións → Axustes |
