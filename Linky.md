```mermaid
journey
    title My working day
    section Go to work
      Make tea: 5: Me
      Go upstairs: 3: Me
      Do work: 1: Me, Cat
    section Go home
      Go downstairs: 5: Me
      Sit down: 5: Me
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