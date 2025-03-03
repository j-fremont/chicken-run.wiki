Avec Raspian Bullseye.

### Streaming

Côté Raspberry.
```
libcamera-vid -t0 --width 1920 --height 1080 --framerate 10 --nopreview --codec h264 --profile high --intra 5 --listen -o tcp://0.0.0.0:8494
```

Côté VLC.
```
vlc tcp/h264://192.168.1.46:8494
```




Il faut installer picamera2.

https://datasheets.raspberrypi.com/camera/picamera2-manual.pdf

Installation des paquets.

Modification de /boot/config.txt.

La caméra est détéctée par l'outil mais le programme de test de PiCamera2 renvoie un problème DRM.

https://github.com/raspberrypi/rpicam-apps/issues/668

Dû au Rpi 1 Model B ?

https://www.tomshardware.com/how-to/use-raspberry-pi-camera-with-bullseye