# Your privacy

Home has no carrier apps and nothing that sends your data to anyone. Here's how to control the microphone and camera, and everything that can leave the screen: where it goes and when.

## Microphone and camera

You choose them in the setup wizard, under **Your privacy**. To change it later:

- The microphone, with **Microphone** in the launcher's top menu or in the control centre, in Android's Quick Settings or in the [Web panel](panel-web.md).
- Both, in Android's Quick Settings, in the Web panel, in **Set up Home → Privacy** or in **Settings → Security & privacy → Privacy controls**: **Microphone access** and **Camera access**.

![On the start screen, the Home menu comes down from the top: Wi-Fi, Bluetooth, microphone, Do not disturb and more](../imagenes/capturas/en/menu-de-arriba.webp)

With access turned off, no app can use them, even if it has permission.

While an app is using the microphone or the camera, the launcher's top menu tells you which app it is. Android would also show a coloured dot in a corner; Home ships with it off, because with “Hey Home” on it would always be there.

## What leaves the screen

| What | Where to | When |
| --- | --- | --- |
| Checking for updates | The Home server | When it checks, according to the automatic check, or when you tap **Check now** |
| Downloading a version of Home | The Home server, which counts it and sends you on to GitHub, where it's downloaded from | Only when you download it |
| Updating the Home apps | The same as a version of Home | By themselves after each check, if **Update automatically** is on, as it is by default |
| New version notice in the ticker | The Home server | With the ticker on; it's on by default and you turn it off in Ambiente |
| Help improve Home | The Home server | Once a day and after each update, anonymously; it's on by default and you can turn it off |
| Reporting a problem | The Home server | When you tap **Send** and, while the report is still open, every 6 hours to see if there's an answer |
| The weather and the city search | Open-Meteo | With Ambiente, when you choose your city and when you ask Voice about the weather |
| The rain radar | RainViewer | With the rain alert on |
| The aircraft | adsb.lol, adsb.fi, adsbdb.com and planespotters.net | With the aircraft alert on |
| The news | The sources you choose | With the headlines or the bulletin on |
| The backgrounds and the map | GitHub, where Home is published | The backgrounds, once when you download the pack; for the map, only the pieces for your area |
| The voices and speech recognition for Voice | The Home server | When they're downloaded, if you use Voice |
| Snapcast and droidVNC-NG | GitHub, where their authors publish them | When you turn them on in Extras |

Those services only get what they need: the city or area you're looking at, never who you are. None of them needs an account or a key.

## What stays at home

- **Cast** works over your home network or directly from one device to the other. What you send doesn't go through the Internet, except for videos you send from the player on an iPhone, iPad or Mac: the screen fetches those by itself.
- **Monitor** doesn't use the Internet: what it shows never leaves the screen.
- The **Home Assistant dashboard** only talks to your Home Assistant. Fully Kiosk is downloaded from its website once, when it's installed.

## When it checks for updates

Every time it checks, the screen says which version of Home it has. With “Help improve Home” on, it's also counted once a day, to know how many screens are on each version. It carries nothing that identifies the screen or you, and the IP address isn't stored.

Everything else in [“Help improve Home”](busqueda-y-ayudar.md) is optional: it's on by default and you can turn it off whenever you like.
