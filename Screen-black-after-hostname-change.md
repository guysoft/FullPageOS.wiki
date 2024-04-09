After changing the hostname the screen stays black. To fix this the "SingletonLock" has to be removed, see [#508](https://github.com/guysoft/FullPageOS/issues/508)

`
rm -rf /home/pi/.config/chromium/SingletonLock
`

Reboot the Pi and Chrome starts again.