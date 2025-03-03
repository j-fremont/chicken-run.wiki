Flasher Raspbian sur une carte SD.

```
dd bs=4M if=2023-05-03-raspios-bullseye-armhf-lite.img of=/dev/sda
```

Dans /boot/config.txt.

```
dtoverlay=vc4-fkms-v3d
dtoverlay=imx219
```
