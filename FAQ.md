## Table of Contents

[//]: # (This is a comment that will not be included in the HTML output)
[//]: # (If you add another FAQ please don't forget to add a link to it in the toc)

  * **General**
    * [How to rotate the screen to a vertical position?](#how-to-rotate-the-screen-to-a-vertical-position)

  * **Network**

    * [Why does FullPageOS not load the WLAN?](#why-does-fullapgeos-not-load-the-wlan)
    * [I can't reach my FullPageOS under fullpageos.local under Windows, why?](#i-cant-reach-my-fullpageos-under-fullpageoslocal-under-windows-why)

  * **UI**
    * [Can I hide the navigation bar on the top](#Can-I-hide-the-navigation-bar-on-the-top)

----

## General
----

## Network


### Why does FullPageOS not load the WLAN?

All you have to do is edit ``fullpageos-network.txt`` in the boot folder of the SD card from your computer or laptop.
You can read about the full process in the [FullPageOS README](https://github.com/guysoft/FullPageOS#how-to-use-it)

### I can't reach my FullPageOS under fullpageos.local under Windows, why?

That ``.local`` part makes it a special address. Linux and MacOS already know how to understand it, Windows needs a little extra help.

You'll have to download the [Bonjour Print Services for Windows](http://support.apple.com/kb/DL999) and install them. Then make sure your Windows Firewall allows Traffic on UDP Port 5353 and grant internet access to the ``mDNSresponder.exe`` (part of the Bonjour support you just installed).

### How to rotate the screen to a vertical position?

To rotate the screen, you need to edit the `/boot/config.txt` file, and add `lcd_rotate=2`



----

**Note:** This will only work if you home LAN is not set up to use ``.local`` as it's own LAN specific top level domain. This should usually not be the case, but if it is and you can't get your home LAN setup differently (e.g. by switching to ``.lan``) you'll need to access your FullPageOS instance by its IP address, sorry.

----

### Can I hide the navigation bar on the top?

Sure there are two ways. The UI has an option to unpin the navigation bar, which is pinned by default. Attached is a picture of the button.
Also, if you are serving one page, you can disable FullPageDashboard, the default app entirely.
![Screenshot_20220315_122523](https://user-images.githubusercontent.com/325670/158358366-e6479c9e-68dc-43ba-8fef-820ec0eedd42.png)
