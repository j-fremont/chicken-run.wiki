## Nouvelle tentative

Avec un Raspian Bullseye.

Il faut installer picamera2.

https://datasheets.raspberrypi.com/camera/picamera2-manual.pdf

Installation des paquets.

Modification de /boot/config.txt.

La caméra est détéctée par l'outil mais le programme de test de PiCamera2 renvoie un problème DRM.

https://github.com/raspberrypi/rpicam-apps/issues/668

Dû au Rpi 1 Model B ?

https://www.tomshardware.com/how-to/use-raspberry-pi-camera-with-bullseye

## Deuxième tentative avec une caméra Raspberry Pi.

https://projects.raspberrypi.org/en/projects/getting-started-with-picamera.

```
sudo raspi-config
```

Aller dans Interfacing Options, Caméra et activer la caméra puis rebooter.

Prendre une photo après 5 secondes.
```
raspistill -o image.jpg
```

Pour contrôler la caméra en Python (voir wiki WiringPi), installer le module picamera.
```
pip install picamera
```

### Streaming

Côté Raspberry.
```
raspivid -t 0 -w 640 -h 360 -fps 25 -l -o tcp://0.0.0.0:3333
```

ou Crontab.

```
$ crontab -e
```

Ajouter la ligne.

```
@reboot raspivid -t 0 -w 640 -h 360 -fps 25 -l -o tcp://0.0.0.0:3333
```

Changer l'éditeur crontab.
```
$ select-editor
```

Côté VLC.
```
vlc tcp/h264://192.168.1.62:3333
```

Ou alors, côté Raspberry.
```
sudo apt-get install vlc
raspivid -o - -t 0 -hf -w 640 -h 360 -fps 25 | cvlc -vvv stream:///dev/stdin --sout '#rtp{sdp=rtsp://:8554}' :demux=h264
```

Et ouvrir VLC, Média/Ouvrir un flux réseau... sur rtsp://192.168.1.62:8554/.

Utilisation avec Python.

```
$ sudo apt-get install python-pip python-dev
$ pip install picamera
```

## Première tentative avec une ancienne webcam

Voir même sujet dans le wiki du projet car-control.

