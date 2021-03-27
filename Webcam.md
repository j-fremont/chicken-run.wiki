Première tentative avec une ancienne webcam : voir même sujet dans le wiki du projet car-control.

## Deuxième tentative avec une caméra Raspberry Pi.

https://projects.raspberrypi.org/en/projects/getting-started-with-picamera.

```
$ sudo raspi-config
```

Aller dans Interfacing Options, Caméra et activer la caméra puis rebooter.

Prendre une photo après 5 secondes.
```
$ raspistill -o image.jpg
```

Pour contrôler la caméra en Python (voir wiki WiringPi), installer le module picamera.
```
$ pip install picamera
```

### Streaming

Côté Raspberry.
```
$ raspivid -t 0 -l -o tcp://0.0.0.0:3333
```

Côté VLC.
```
$ vlc tcp/h264://192.168.1.62:3333
```

