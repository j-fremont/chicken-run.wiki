Sur https://crontab.guru/.

Sur le raspberry.

```
$ crontab -e
```

Pour prendre une photo toutes les 3 heures de 6h00 à 21h00, tous les jours, ajouter.

```
0 6-21/3 * * * python /home/pi/chicken-run/light-and-picture.py 25
```

Vérifier.

```
$ crontab -l
```
