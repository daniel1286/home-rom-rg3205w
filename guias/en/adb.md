# ADB debugging

ADB lets you control the screen from a computer with commands: install apps, read the log, copy files. It comes turned off and is only for those who need it.

> [!WARNING]
> With ADB on, anyone with access to your network can try to control the screen. Only turn it on while you're using it and turn it off when you're done.

## Turning it on

### In the setup wizard

In **Extras**, open **More options** and, under **For experts**, **Debugging (ADB)**. Turn on **USB debugging** and, if you want it without a cable, **Debugging over the network**. The address to connect to shows underneath, always with port 5555. It comes turned off. Later you change it the same way in **Set up Home**, in the **Extras** row.

### From Settings

1. In **Settings → About device**, tap **Build number** seven times. **Developer options** appear.
2. Go to **Settings → System → Developer options**.
3. Turn on **USB debugging** or **Wireless debugging**.

The first time a computer connects, the screen asks whether you allow it.

## Over the network

With **Debugging over the network** turned on in the setup wizard, the screen always listens on port 5555 and stays that way after restarting. On the computer:

`adb connect <screen IP>:5555`

The first time, the screen asks whether you allow that computer. The IP shows in the setup wizard, below the switch.

If you'd rather use Android's **Wireless debugging**, in **Developer options**, you pair it with a code (`adb pair`) and its port changes every time it's turned on.

## Over a cable

You need the same cable you used to install Home: on the Rev5, with the adapter to the internal connector. It's in the [installation guide](../INSTALL.md#2-rev4-or-rev5-and-connecting-it-to-the-pc).

> [!IMPORTANT]
> With the computer's USB cable connected, the screen doesn't finish starting up. Unplug it before restarting.

## Turning it off

In **Set up Home → Extras → For experts → Debugging (ADB)**, turn off **Debugging over the network** and **USB debugging**. If you used Android's, also turn off **Wireless debugging** in **Developer options**.
