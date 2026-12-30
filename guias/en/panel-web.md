# Web panel

With the web panel you can see how the screen is doing and change its settings from your phone or computer browser, without touching it. It only works at home and comes turned off: you only have it if you choose it.

## Turn it on

- **In the setup wizard**, turn on **Web panel** in **Extras**. It's installed and turned on.
- **If you updated from 2.0**, it's offered in “What's new”, under **Web panel**, with the **Turn on** button: it takes you to **Extras**, and you turn it on there.
- **If you didn't tick it**, add it from **Updates → My Home apps → Removed**, with **Install**. It's added turned off.
- **If you already have it**, open the **Web panel** app and turn on the **On** switch, at the top right.

While it's on, there's a permanent notification, “Web panel on”, with a **Turn off** button.

## Pair your phone or computer

1. On the screen, open the **Web panel** app. Under **Open the panel** you see the address and a QR code.
2. Scan the code with your phone, or type the address exactly as it appears, with the `:8443` at the end. If you type it without `https://`, the screen takes you to the secure version by itself.
3. The first time, the browser warns that the certificate isn't from a known authority. That's normal: it belongs to this screen. Check that its fingerprint (SHA-256) is the one in the app: it's under **Open the panel**, when you tap **More details**. In the browser, you see it by tapping the warning or the padlock next to the address and opening the certificate details. If it matches, carry on.
4. Under **Pair this browser**, tap **Ask for the code**. The 6-digit code appears on the screen; it's valid for 2 minutes.
5. Type it in **Code from the screen**. If you like, give the device a name so you can recognise it later in the list.
6. Tap **Pair**.

You're in the panel. From then on, that browser goes straight in, without a code.

> [!TIP]
> If a code you didn't ask for appears on the screen, tap **Close** and that code stops working. Someone on your network, even a guest's phone connected to your Wi-Fi, is trying to pair a browser.

## What you can do

| Section | What's there |
| --- | --- |
| Now | What the screen is showing and whether it's fine or there's something to look at. With one tap: the screen, **Fireplace**, **Do not disturb**, **Microphone**, **Cast** and **Alarm**. Also the brightness, the volume and the music that's playing |
| Screen | How you want it to look: Android, Home or Cupertino. With Cupertino, the **Face**; with Home, which pieces show. And what shows at rest: the weather city, night and brightness, rain and flights, and **Holidays and birthdays**. The background and the news appear with Android and with Home; the clock and the design, only with Android. Also **Text size** and **Alarm** |
| Voice and sound | Who answers you, the wake word, the Voice languages, the alarm volume and **Speaker for your phone** |
| Cast | Turning it on or off, who can send, stopping what's being received and **Send to the TV** |
| Games | With [Arcade](arcade.md) on the display: upload games, open them there, keep a copy of your saves or put it back, collections and deleting |
| Versions | Whether Home is up to date, downloading and installing the new version, and how often it checks by itself. And the **Home apps**, each with its status, to add, remove, stop or restart it |
| System | How it's running, the **Android log**, without personal data, **Language, time and name**, **Privacy**, who can use the panel, the latest changes and **Restart…**, with two confirmations in the browser and a 15-second countdown on the screen, with **Cancel** |
| Help | With the button at the top: the **Home manual**, the same one as in the Help app, to search and read in the page's language. With the Help app on the screen, also **Report a problem** and **My reports** |

What can never be done from the panel: change the Wi-Fi or its password, ADB debugging, root or certificates; add or remove apps that aren't from Home; use the camera or listen through the microphone.

## Report a problem from the browser

In **Help → Report a problem** you report a fault without going to the screen. The browser doesn't send it: the Help app on the screen does, just as if you reported it there, and it stays in its **My reports** list.

1. In **What is it about?**, choose the part of Home that fails.
2. In **What happens**, say what you were doing, what you expected and what happened.
3. If you like, tick **Attach the system log**.
4. Tap **Review**. In **This is what is sent** you see exactly what will leave the screen, already without emails, web addresses, IP, MAC, home network names or access keys.
5. Tap **Send**. You get a code, such as `H-7K3Q2M`. The answer shows up in **My reports**, here and in the Help app.

> [!NOTE]
> Without the Help app on the screen, this part doesn't appear; the manual does. More in [Report a problem](contar-un-problema.md).

## Safe at home

- It only listens on the home Wi-Fi and rejects anything that doesn't come from home. It doesn't open anything on your router or go through any cloud.
- Everything is encrypted (HTTPS), with this screen's own certificate. Its key is kept in the Android keystore and never leaves the screen.
- Every change shows up briefly on the screen and is logged in **Latest changes**, with the device that made it.
- A browser that isn't used for 90 days has to be paired again.

## If pairing doesn't work

| What happens | What to do |
| --- | --- |
| The code doesn't appear on the screen | Open the **Web panel** app on the screen and tap **Pair**: it shows the code in use or a new one |
| “That's not the code. … tries left.” | Look carefully at the code on the screen and type it again |
| “The code has expired. Ask for another one.” | The 2 minutes are up: tap **Ask for the code** again |
| “Too many tries with that code. Ask for another one.” | Ask for a new code |
| “This device has no tries left with this code…” | Each device gets 2 tries per code. Wait for it to expire, after 2 minutes, and ask for another one |
| “Several codes in a row were wrong…” | Open the **Web panel** app on the screen and tap **Pair** |
| “Wait … seconds before asking for another code.” | Wait as long as it says and ask again |
| “There are already 12 paired devices. Remove one from the screen.” | In the app, under **Paired devices**, remove one you no longer use |

## Remove a device or turn off the panel

- **On the screen**, in the **Web panel** app: under **Paired devices**, tap **Remove** on one or, if there's more than one, **Remove all**.
- **In the browser**: under **System → Who can use this panel**, tap **Remove** on the one you want, or **Unpair this browser** at the bottom. That browser will ask for the code again.
- **To turn it off**: tap **Turn off** in the notification or turn off the **On** switch in the app. When it's off, nothing is listening.
- If you think someone has a copy of the certificate, in the app, under **Open the panel → More details**, tap **Make a new certificate** and confirm with **Make a new one**. The fingerprint changes and every browser will warn you once more.

## Remove it or add it back

The web panel uninstalls like any app, and you add it back from **Updates → My Home apps → Removed**. It's explained in [Remove or reinstall apps](quitar-o-poner-apps.md).

- When you add it back, it's installed turned off: open the app and turn on the **On** switch.
- The screen makes a new certificate: every browser will warn you once more and you'll have to pair them again.
- Updating the panel, on the other hand, doesn't change the certificate, and browsers keep getting in without a code.
