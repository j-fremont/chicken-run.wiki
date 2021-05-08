Flash Raspbian in a SD card.

```
$ dd bs=4M if=2018-11-13-raspbian-stretch-lite.img of=/dev/sdb conv=fsync
```

Pour ouvrir un SSH dès la première connexion, placer un fichier vide nommé *ssh* sur la partition boot.

Et éditer un fichier wpa_supplicant.conf au même endroit.

```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=<Insert 2 letter ISO 3166-1 country code here>

network={
 ssid="<Name of your wireless LAN>"
 psk="<Password for your wireless LAN>"
}
```

Puis installer.

```
$ sudo apt-get update
$ sudo apt-get install git
$ git clone ...
$ sudo apt-get install python-pip
$ pip install picamera
```

Activer la caméra.

```
$ sudo raspi-config
```

Interface Options, Camera, Yes.