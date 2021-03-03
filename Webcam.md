Première tentative avec une ancienne webcam : voir même sujet dans le wiki du projet car-control.

### Deuxième tentative avec une caméra Raspberry Pi.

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

