# First steps

The first time it's switched on, Home opens a setup wizard that gets the screen ready in a few minutes. It asks one question per screen, in four parts: the basics, your screen, voice and extras. Here's what each one asks, what's best to choose and where to change it later.

## Before you start

- The screen has to be plugged in. It has no battery: if you unplug it, it turns off.
- Have your Wi-Fi password at hand.
- If you're going to use it as a Home Assistant dashboard or as a house speaker, leave your server on: the wizard looks for it on the network.

At the top you see which part you're in and, at the bottom, **Back** and **Next**. With Wi-Fi connected, **Use the recommended settings** shows too: it takes you to the final check with everything chosen. What hardly anyone needs is folded away in **More options**, inside each question. Almost nothing is applied until the end, so you can go back and forth without worrying.

## The basics

**Language.** “Which language should I speak?”. The wizard switches right away and the screen stays in that language. In **More options**, the time zone (Mainland Spain and Balearic Islands, Canary Islands, Ceuta and Melilla, or Portugal), whether the time comes from the Internet, the 24-hour format and your city, which is where the weather, the sun, rain and aircraft come from.

**Wi-Fi.** Choose your network, type the password and tap **Connect**. If it doesn't show up, tap **Search again**. You can carry on with **Continue without Wi-Fi**, but without a connection the Home Assistant dashboard can't be installed and the time can't be set automatically. In **More options** there's the **Screen name**: what it will be called on your network, over Bluetooth and when casting. If you have more than one at home, name it after the room: Living room, Kitchen, Hallway… The static IP and the MAC address are there too, and they have their own guide: [Static IP, MAC and certificates](red-y-certificados.md).

**Checking for updates.** With Wi-Fi connected, the assistant checks for a new version of Home. If it's up to date, it says so and carries on by itself. If there's a new one, it shows you what it brings: **Update now** downloads and installs it, the screen restarts by itself and the assistant carries on where you were; **Later** carries on with the assistant and leaves it waiting in Updates. Without a connection, it carries on by itself. The Home apps update by themselves.

**Text.** Small, Normal or Large. It comes set to Normal. Tap one and the whole screen changes so you can see how it looks. It applies to every Home app, Ambiente included. In **More options** you can also make Settings, the keyboard and the apps you install bigger, in case they feel too small.

## Your screen

**How do you want the screen to look?** Choose one of the three:

| Option | What it's like |
| --- | --- |
| **Android** (normal mode) | The LineageOS home screen, with Home's look, like a tablet. When nobody is using it, Ambiente can come on |
| **Home** (launcher mode) | The big clock, the weather and the news; the apps, in the drawer. When nobody is using it, it stays the same |
| **Cupertino** (launcher mode) | The time, the weather, the calendar and your home as cards. When nobody is using it, a face fills the screen |

![The three ways to use the screen: Android, Home and Cupertino](../imagenes/capturas/en/modo-de-pantalla.webp)

Home and Cupertino are Home's launcher, each with its own look. They're explained in [The Home screen](inicio-de-home.md). You can change it whenever you like in **Screen mode**. In **More options** you choose how you move around the screen: with **Buttons**, visible at the bottom in apps (the default), or with **Gestures**. It changes straight away. It's explained in [Getting around Home](moverte-por-home.md).

Below that, in **Light or dark**, you choose whether it looks **Light**, **Dark** or **Automatic**, which turns dark at night, at the same time as Ambiente's night. Cupertino comes in light and Home in dark. It also applies to Settings and the other apps.

**What shows when nobody is using it?** What comes up after a while without anyone touching it. Touch it and everything comes back. The options depend on what you chose above:

- With Android or with Home: **Time and weather**, over a video background; **Time and weather, still**, over a photo that doesn't move, which uses the least power; or **Fireplace**.
- With Cupertino: **Its clock faces**. You change them on the home screen itself.

In **More options**: with Android, how long before it comes on; with Android or with Home, **How it looks**, to choose the background and what it shows; **Turn the screen off completely**, if you would rather leave nothing lit; **Dim the screen after** (by default, after 5 minutes without touching it the brightness goes down; touch it and it comes back) and **Brightness when dimmed**; and **Night and brightness**. All of this can be changed later in the Ambiente app, except turning the screen off completely, which is in **Set up Home → Rest**.

**What should Ambiente tell you?** This shows with Android, if you chose to have Ambiente come on. You choose your city and whether you want rain alerts, aircraft alerts, the news bulletin and the alarm clock. In **More options**, what it shows, the news, the notifications, the holidays and your own lines. All of it can be changed later in the Ambiente app.

## Voice

**Do you want to talk to the screen?** Choose who answers you. The wake word is heard on the screen, without Internet.

| Option | What it does |
| --- | --- |
| **No** | No voice assistant |
| **Home** | Alarms, timers, the weather or opening an app. All on the screen, without Internet. What you say is not stored and never leaves the screen |
| **Another voice app** | Another assistant's app answers, if you have it. What you say after the wake word leaves your home. It needs that app with your account and **Google apps**, in **Extras** |
| **Home Assistant** | Your Home Assistant answers, inside your home network |

With any of them except **No**, the Voice app is installed and the screen's language is downloaded. In **More options**, the **Wake word**, to call it without touching anything. It's all in [Voice](voz.md).

## Extras

**What else would you like it to do?** Turn on what you'll use: whatever you leave off isn't installed and doesn't keep running.

| Option | What it's for |
| --- | --- |
| Cast | What's on your iPhone, Mac, Windows or Android, seen and heard on this screen. When you turn it on, you choose from which devices in **Receive from** |
| Speaker for your phone | Music from your phone plays here over Bluetooth |
| Web panel | Controlling the screen from the browser on your phone or computer, at home |
| Google apps (microG) | For Google Play apps such as YouTube or Netflix. It uses about 100 MB of memory while running |

In **More options**:

- **More apps**: Monitor, [Arcade](arcade.md), Help, the **Home Assistant dashboard** (your dashboard full screen, opening by itself at startup), the **Home speaker** (plays in sync with the rest of your speakers, from your music server), **Control the screen from a computer**, F-Droid, Aurora Store and, if you want them, **Calendar**, **Recorder**, **Music** and **Gallery**, which are downloaded when you choose them.
- **Who can send** to Cast. **With a code the first time** (the default): Apple devices enter a four-digit code shown on the screen, and other devices ask for permission on it. **Anyone at home**: any device on your network can send without asking. **With a password**: Apple devices use a password you choose.
- **For experts**: own certificates, debugging (ADB) and root. They're explained in the [Advanced](README.md#advanced) section.

With Home or Cupertino, **Your home on the home screen** comes next: connect your Home Assistant to see and control your lights and devices. Anything you turn on that needs something more will ask you too: where your Home Assistant is (it looks for it on your network; if it doesn't show up, type the address, for example `homeassistant.local:8123`), the home speaker's music server, how to pair your phone and what works with Google apps.

**Your privacy.** The **Microphone**, the **Camera** and **Help improve Home**: if you like, the screen reports once a day how it's set up. It's on by default, anonymous, and you can turn it off right there. In **More options** you see what is sent and what is never sent.

**All set to start.** Go over what will be set up. Tap any row you want to check and, when it's all right, tap **Start using it**.

The screen tells you what it's doing as it goes. Don't turn it off or unplug it in the meantime. If something doesn't work, it shows it and everything else is left in place. There's no need to restart, unless you change the device's MAC.

Help, Monitor, Voice, the Web panel and the other optional ones can be uninstalled later like any other app.

## Where to change it later

Almost everything can be changed in **Set up Home**: what the screen has set up, in three cards: **Screen**, **Features** and **Device**. Tap what you want and change it: it's saved when you go back. **Undo** leaves it as it was. You open it:

- In **Settings**, under **Set up Home**, on the first page.
- In the launcher, with the **Set up Home** button in the top menu (Home) or in the control centre (Cupertino).
- With its icon, among the apps.

![Set up Home: tap what you want to change](../imagenes/capturas/en/configurar-home.webp)

| What | Where, besides Set up Home |
| --- | --- |
| Android, Home or Cupertino | **Screen mode**: in the top menu (Home), in the control centre (Cupertino) or, with Android, in Quick Settings. Also in the [Web panel](panel-web.md) |
| Language | Settings → System → Languages |
| Text size | Settings → Display → Font size |
| Wi-Fi | Settings → Network & internet, or in the launcher's top menu |
| Name | Settings → About device → Device name |
| Everything about rest | Ambiente app |
| Voice | Voice app |
| Cast | Cast app |
| Gestures or buttons | Settings → System → Gestures → System navigation |
| Remove or reinstall an app | Updates → My Home apps |
| Help improve Home | Updates app → Settings |
