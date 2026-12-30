# Common problems

What happens most often and how to fix it. If your problem isn't here or doesn't get fixed, [report it](contar-un-problema.md) and you'll see the answer on the screen itself.

## Screen

### Ambiente doesn't come on

If you're on the Home or Cupertino home screen, that's normal: they have their own resting screen. For Ambiente to come on there too, turn on **Also over the home screen** in **Ambiente → When it appears**. Otherwise, it's down to one of these two things:

1. In the **Ambiente** app, **When it appears** is set to **Never**. Choose a time.
2. An app is keeping the screen on. In Fully Kiosk, turn off its **Keep Screen On** option.

More in [Ambiente](salvapantallas.md).

### It stays black when restarting

With the computer's USB cable connected, the screen doesn't finish starting up. Remove the cable, unplug the screen from the mains and plug it back in.

### The Back, Home and Recents buttons don't show

Home comes with the three buttons, but they don't show on the Home or Cupertino home screens. If they don't show in other apps either, gestures are turned on. If you prefer the buttons, go to **Settings → System → Gestures → System navigation** and choose **3-button navigation**. The gestures are explained in [Getting around Home](moverte-por-home.md).

### The power button does nothing

A short press turns off the display and a long press opens the menu to turn off or restart. If you use Fully Kiosk, check that its option to disable the power button isn't turned on.

## Cast

### The iPhone or the computer can't see the screen

- Check that both are on the same Wi-Fi network. Guest networks on routers usually don't let devices see each other.
- In the **Cast** app, check that it's turned on and that what you're using is on under **Sources**.

### The picture is black

Paid movies and series can't be sent to another screen because of their copy protection. Everything else shows normally.

### It drops out or stutters

The picture travels over Wi-Fi. Move the screen or the device closer to the router and, if you can, use the 5 GHz network. In **Cast → Picture and sound**, **Like the screen** is lighter on the network than **High (1080p)**.

## Sound and Bluetooth

### The Bluetooth speaker disconnects

In **Settings → Connected devices**, tap the speaker, choose **Forget** and pair it again. Keep it close to the screen while you do it. A headset with a microphone connected to the screen only plays sound. Your phone's calls can be answered here, if you connect the phone to the screen over Bluetooth.

### It doesn't play in sync with the rest of the house

Open the **Snapcast** app and check that it's connected to your music server. If the server can't see the screen, give it a name from the server itself. See [House speaker](altavoz-de-casa.md).

## Wi-Fi and time

### No Wi-Fi networks show up

In the setup wizard, or in **Set up Home → Wi-Fi and name**, tap **Search again**. If still none show up, restart the screen with a long press of the power button.

### The time is wrong

The screen has no clock battery: it gets the time from the Internet. In **Settings → System → Date & time**, check that automatic time is on and that the time zone is yours.

## Updates

### The update won't install

The **Updates** app tells you why. The most common causes:

- **Remove the USB cable**: with the computer's cable connected, it doesn't finish starting up.
- **No space**: it needs twice the size of the version. Free up some space and try again.
- **The connection was lost**: what was downloaded is kept; when you try again, it picks up where it left off.

Each message is explained in [If an update won't install](si-no-se-instala.md). Your apps, settings and data aren't touched.

### It doesn't tell you about new versions

In **Updates → Settings**, look at **Automatic check**: if it's set to **Never**, it won't let you know. You can check whenever you like with **Check now**.

## Dashboard and apps

### The dashboard doesn't open at startup

Fully Kiosk has to be the home app. Go to **Settings → Apps → Default apps → Home app** and choose **Fully Kiosk Browser**. If it opens but stays blank, check your Home Assistant's address in Fully.
