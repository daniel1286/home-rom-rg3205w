# Home Assistant dashboard

The screen can show your Home Assistant dashboard full screen and open it by itself every time it's switched on. Fully Kiosk does this, and the setup wizard installs it if you turn on **Home Assistant dashboard**.

## How it's set up

In the setup wizard:

1. In **Extras**, open **More options** and turn on **Home Assistant dashboard**, under **More apps**.
2. Under **Where is your Home Assistant?**, tap **Connect** on the one it has found or type its address, for example `homeassistant.local:8123`.

When you apply, the wizard downloads Fully Kiosk from its website, checks that it's the genuine one, gives it your Home Assistant's address and sets it as the home screen. Once it's done, your dashboard shows up.

## If your Home Assistant uses https with its own certificate

Add the certificate in the setup wizard, under **Extras → More options → For experts → Own certificates** (a .crt or .pem file), so the dashboard accepts it. See [Static IP, MAC and certificates](red-y-certificados.md).

## Changing the address

You change the address in Fully Kiosk's settings: swipe in from the left edge to open its menu, go to its settings and change the start page (**Start URL**).

Some of Fully's options are paid; you don't need them to show the dashboard.

## With Ambiente

If you want Home's Ambiente to come on with the dashboard:

- In Fully, turn off its option that keeps the screen on (**Keep Screen On**). Otherwise Ambiente never comes on.
- Don't use Fully's own screensaver at the same time.

More in [Ambiente](salvapantallas.md).

## Going back to the usual home screen

If you stop using the dashboard, change the home screen: swipe down from the top, open **Settings** with the gear and go to **Apps → Default apps → Home app**. Choose the home screen you had; **Trebuchet** is the Android one. Or, more easily: in **Set up Home → Extras → More apps**, turn off **Home Assistant dashboard**. The dashboard is removed and your home screen comes back.
