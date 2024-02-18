Librairies C à installer sur Raspberry pour utiliser le GPIO en C.

## BCM2835

http://www.airspayce.com/mikem/bcm2835/

Installer la librairie C BCM2835.

```
wget http://www.airspayce.com/mikem/bcm2835/bcm2835-1.XX.tar.gz
tar zxvf bcm2835-1.XX.tar.gz
cd bcm2835-1.XX
./configure
make
sudo make check
sudo make install
```

## WiringPi

https://github.com/WiringPi/WiringPi

```
git clone https://github.com/WiringPi/WiringPi.git
cd WiringPi
./build
```


