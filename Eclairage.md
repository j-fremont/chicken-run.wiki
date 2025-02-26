Avec un jeu de LEDs blanches.

Tentative d'alimentation des LEDs directement à partir des GPIO du Raspberry (3.3V) : Imax plutôt limité à 30mA apparemment, mais ne fonctionne pas.

On va donc alimenter les LEDs sur le 5V du Raspberry (pas de limitation du Imax), et contrôler la tension avec un transistor. Comme pour le circuit déjà réalisé dans le projet rpi-cooling.

L'utilisation d'une résistance de 1.2k permet de limiter l'intensité dans les LEDs.

Duty cycle | I mesurée
-|-
0% | 0mA
25% | 11.2mA
50% | 21.5mA
75% | 31.8mA
100% | 43.1mA

![pictures/chicken-run_bb.jpg](https://github.com/j-fremont/chicken-run/blob/master/pictures/chicken-run_bb.jpg)

Tension max aux bornes d'une LED.

![pictures/LED.jpg](https://github.com/j-fremont/chicken-run/blob/master/pictures/LED.jpg)

Circuit réalisé avec une stripboard.

![pictures/chicken-run_stripboard.png](https://github.com/j-fremont/chicken-run/blob/master/pictures/chicken-run_stripboard.png)

Utilisation avec Python.

```
sudo apt-get install python-pip python-dev
```

```
sudo pip install RPi.GPIO
```
