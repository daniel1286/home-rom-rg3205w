# Voice

The Voice app turns your voice into text on the screen itself, without the Internet. With it you dictate with the keyboard microphone and talk to apps that understand speech, and it also reads aloud. If you like, it also brings a voice assistant that sets alarms, changes the volume or tells you the time and the weather. It's optional and, if Home answers you, what you say never leaves your home.

## Add it

- **In the setup wizard**, in **Do you want to talk to the screen?**, choose who answers you: **Home**, **Another voice app** or **Home Assistant**. The app is installed and the screen's language is downloaded.
- **If you updated from 2.0**, it's offered in “What's new”, under **Voice without the Internet**.
- **If you didn't tick it, or you removed it**, add it from **Updates → My Home apps → Removed**.

![My Home apps, in Updates: the installed ones and the removed ones, with Install](../imagenes/capturas/en/apps-de-home.webp)

When you add it, the screen lets it use the microphone, makes it Android's voice input and turns on its microphone on the keyboard. If the microphone is turned off in **Privacy controls**, voice won't work.

## Dictate

- **In any text field**, tap the keyboard microphone and speak. What you say is typed for you, with its spaces and capital letters.
- **In apps that ask for your voice**, like a voice search, you see “Speak now”.

![Voice: the button to dictate and the languages it has installed](../imagenes/capturas/en/voz.webp)

It stops listening at the end of the sentence, or after 6 seconds without hearing anything. On the voice keyboard you have **Delete**, **Enter** and **Back to the keyboard**.

To try it, open the **Voice** app and, under **Try it**, tap the microphone and ask for something: it really does it and answers right there.

## Languages

Each language is downloaded once and then works without the Internet. The app downloads the screen's language and, if you change it, downloads the new one.

| Screen language | What's downloaded |
| --- | --- |
| Spanish, Catalan, Basque and Galician | The Spanish model, about 40 MB |
| English | The English model, about 41 MB |
| Portuguese | The Portuguese model, about 32 MB |

In the **Voice** app, under **Languages**, you can download another one with **Download** or remove one with **Remove**.

> [!NOTE]
> In Catalan, Basque and Galician, Voice understands Spanish: you dictate and give commands in Spanish. The answers appear on the screen in your language, and the reading voice is the Spanish one.

## The voice assistant

You turn it on in the setup wizard, when you choose who answers you, or later in **Set up Home → Voice** or in the **Voice** app, under **Assistant**, with **Use the assistant**.

Say your [wake word](#wake-word) or, in the **Voice** app, under **Assistant**, tap **Open the assistant**. While it's listening, with the Home theme some waves move at the bottom and, with Cupertino, a sphere of colours appears and the edge of the screen lights up. What it understands shows in large text and the answer, on a card. It answers on the screen and out loud too, with the voice for your language ([Reading aloud](#reading-aloud)). The card closes by itself after a few seconds, or sooner with the ×. Depending on the answer, it has buttons such as **Ask more** or **Open in Clock**.

| To | Say, for example |
| --- | --- |
| Set an alarm | “Set an alarm for seven thirty”, “Wake me up at eight” |
| See or cancel your alarms | “Show my alarms”, “Cancel the alarm” |
| Set a timer | “Set a timer for ten minutes”, “Set a timer for an hour and a half” |
| Change the volume | “Turn the volume up”, “Set the volume to fifty”, “Mute”, “Unmute” |
| Change the brightness | “Turn the brightness up”, “Set the brightness to fifty” |
| Ask the time or the day | “What time is it?”, “What day is it?” |
| Ask about the weather | “What's the weather?”, “What's the weather tomorrow?” |
| Open an app or the settings | “Open Cast”, “Open the settings” |
| Find out how the screen is doing | “How's the screen?”, “How's the wifi?” |
| Check for updates | “Check for updates” |
| Start or stop the screensaver | “Start the screensaver”, “Stop the screensaver” |
| Ask for help | “How do I change the background?” |

The weather is for the city you chose in Ambiente. If there isn't one, the assistant asks you to choose it.

## Wake word

It lets you call the assistant without touching anything. If you choose who answers you in the setup wizard or in **Set up Home → Voice**, it's turned on. If you only have the Voice app, it comes turned off.

1. In the **Voice** app, under **Assistant**, turn on **Wake word**. It shows up when **Use the assistant** is on.
2. Choose one: “Hey Home”, “Hello Home”, “Hey screen” or “Assistant”.
3. Or tap **Write my own**, type it in **Your wake word** and tap **Use**. If it's very short or something people say a lot, it warns you that the screen would wake up by mistake. Another assistant's wake word isn't accepted.

While it's on, the microphone is always listening, without storing or sending anything, and the launcher's top menu says so. If Voice is Android's assistant, as Home sets it, there's no other notice. If you chose another app as the assistant, Voice listens all the same, with a permanent notification: “Listening for "Hey Home"”. To change the wake word or turn it off, go back to **Assistant** in the **Voice** app.

## Reading aloud

Voice also reads aloud: it gives a voice to the assistant's answers and to apps that read text out. When you choose the assistant, the voice for the screen's language is downloaded. In the **Voice** app, under **Speak**, you can download another one, try it with **Try it** or remove it with **Remove**.

![Voice: reading aloud and its voice](../imagenes/capturas/en/voz-hablar.webp)

It uses free voices, one per language: Spanish (also for Catalan, Basque and Galician) and English. In Portuguese, the assistant only answers on the screen. The voice is downloaded once, like the languages, and you change its speed in **Settings → System → Languages → Text-to-speech output**.

> [!NOTE]
> Up to 2.1, another app did this: Spoken Voice. Since 2.2 it's part of Voice, and Spoken Voice is removed by itself.

## Your privacy

- **When you dictate**, it only listens when you tap a microphone, and stops listening at the end of the sentence.
- **With the wake word**, it's always listening, but only to catch that phrase: everything else is thrown away at once, nothing is stored or sent.
- **Everything happens on the screen** if Home answers you: the audio is never stored and never leaves your home. With **Another voice app**, that app hears what you say after the wake word, and it leaves your home. With **Home Assistant**, it goes to your Home Assistant over your home network.
- **The Internet** is only needed to download the languages and the voices, from Home's address, and for the assistant to tell you the weather.

## Remove it

Voice uninstalls like any app: Android removes its voice keyboard and, the next time the screen starts, it sets Android's voice input back the way it was. To add it back, see [Remove or reinstall apps](quitar-o-poner-apps.md).
