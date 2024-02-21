```mermaid
sequenceDiagram
    Linky->>Rpi: data
    Rpi->>InfluxDB: data
```

- HISTORIQUE MODE TIC : 1200 bauds
- STANDARD MODE TIC : 9600 bauds

```
ls -l /dev/tty*
crw-rw----. 1 root dialout 188, 0 Jan 21 11:05 /dev/ttyUSB0
sudo usermod -a pi -G dialout
```

For the changes to take effect, log out from your user account and log in back again.

```
sudo picocom -b 1200 -d 7 -p e -f n /dev/ttyS0
```