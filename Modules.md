```
lsmode
insmode
rmmod
modinfo
```

```
cat /etc/modules
less /proc/modules
```

Compiler un module.

Il faut compiler le module avec les sources du noyau sur lequel on va insérer le module.

## Récupérer les sources du noyau

Les sources ne sont pas dans /usr/src comme pour les autres distros.

Pour Raspbian, on les récupère avec rpi-source (https://github.com/RPi-Distro/rpi-source).

S'utilise avec Python3. Si Python2 par défaut dans /usr/bin, créer un lien dans /usr/local/bin.

```
sudo ln -s /usr/bin/python3 /usr/local/bin/python
```


