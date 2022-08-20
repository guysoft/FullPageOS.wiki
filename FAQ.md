## Table of Contents

[//]: # (This is a comment that will not be included in the HTML output)
[//]: # (If you add another FAQ please don't forget to add a link to it in the toc)

  * **Network**

    * [Why does FullPageOS not load the WLAN?](#why-does-fullapgeos-not-load-the-wlan)
    * [I can't reach my FullPageOS under fullpageos.local under Windows, why?](#i-cant-reach-my-fullpageos-under-fullpageoslocal-under-windows-why)

  * **General**
    * [How to rotate the screen to a vertical position?](#how-to-rotate-the-screen-to-a-vertical-position)

  * **UI**
    * [Can I hide the navigation bar on the top](#Can-I-hide-the-navigation-bar-on-the-top)

----

## Network


### Why does FullPageOS not load the WLAN?

All you have to do is edit ``fullpageos-network.txt`` in the boot folder of the SD card from your computer or laptop.
You can read about the full process in the [FullPageOS README](https://github.com/guysoft/FullPageOS#how-to-use-it)

### I can't reach my FullPageOS under fullpageos.local under Windows, why?

That ``.local`` part makes it a special address. Linux and MacOS already know how to understand it, Windows needs a little extra help.

You'll have to download the [Bonjour Print Services for Windows](http://support.apple.com/kb/DL999) and install them. Then make sure your Windows Firewall allows Traffic on UDP Port 5353 and grant internet access to the ``mDNSresponder.exe`` (part of the Bonjour support you just installed).

> **Note:** This will only work if you home LAN is not set up to use ``.local`` as it's own LAN specific top level domain. This should usually not be the case, but if it is and you can't get your home LAN setup differently (e.g. by switching to ``.lan``) you'll need to access your FullPageOS instance by its IP address, sorry.

----

## General

### How to rotate the screen to a vertical position?

- Legacy Mode (Raspberry Pi 3 or older):
  - To rotate the screen, you need to edit the `/boot/config.txt` file, and add `lcd_rotate=2`
- Raspberry Pi 4 (option 1):
  - Make sure that no `dtoverlay` configuration is set. Especially not `dtoverlay=vc4-kms-v3d` or `dtoverlay=vc4-fkms-v3d`. This would use the OpenGL drivers and these do not allow display config via `config.txt`.
  - Increase GPU Memory to at least 128MB: `gpu_mem=128`
  - Rotate: 
    ```
    # 1 is 90 degrees. 2 is 180 degress. 3 is 270 degrees.
    display_hdmi_rotate=1
    ```
  - Complete example:
    ```
    # ......config

    [pi4]
    # Enable DRM VC4 V3D driver on top of the dispmanx display stack
    # disabling, since fkms does not allow rotation via config.txt
    # https://www.raspberrypi.com/documentation/computers/config_txt.html#display_hdmi_rotate
    #dtoverlay=vc4-fkms-v3d
    max_framebuffers=2

    [all]
    # enable raspicam
    start_x=1
    # gpu_mem=128
    disable_splash=1
    # disable all new rpi4 display driver, use legacy by commenting out dtoverlay
    # https://www.raspberrypi.com/documentation/accessories/display.html
    # dtoverlay=vc4-kms-v3d

    # increase gpu_mem for display rotate
    gpu_mem=256
    # Rotate HDMI screen
    # 1 is 90 degrees. 2 is 180 degress. 3 is 270 degrees.
    display_hdmi_rotate=1
    # only for lcd screens # 180?
    # display_lcd_rotate=1
    # only used for syncing touch wich screen 1=180? flip?
    # lcd_rotate=1
    ```

- Raspberry Pi 4 (option 2) (tested os:2021-05-30 via rpi imager tool; test date 2022-08-21; only one hdmi is tesed):
  - add some lines of code of this file and done
  [https://github.com/guysoft/CustomPiOS/blob/devel/src/modules/gui/filesystem/home/pi/scripts/start_gui#L6](https://github.com/guysoft/CustomPiOS/blob/devel/src/modules/gui/filesystem/home/pi/scripts/start_gui#L6)

  ```
  # Rotate screen if needed, see 'xrandr -h' for options.
  DISPLAY_ORIENTATION=normal
  # optional are: normal left right inverted

  if [[ "${DISPLAY_ORIENTATION}" != 'normal' ]];
  then
    xrandr --orientation ${DISPLAY_ORIENTATION}
  fi
  ```

### Can I hide the navigation bar on the top?

Sure there are two ways. The UI has an option to unpin the navigation bar, which is pinned by default. Attached is a picture of the button.
Also, if you are serving one page, you can disable FullPageDashboard, the default app entirely.
![Screenshot_20220315_122523](https://user-images.githubusercontent.com/325670/158358366-e6479c9e-68dc-43ba-8fef-820ec0eedd42.png)
