```mermaid
classDiagram
Class01 <|-- AveryLongClass : Cool
Class03 *-- Class04
Class05 o-- Class06
Class07 .. Class08
Class09 --> C2 : Where am i?
Class09 --* C3
Class09 --|> Class07
Class07 : equals()
Class07 : Object[] elementData
Class01 : size()
Class01 : int chimp
Class01 : int gorilla
Class08 <--> C2: Cool label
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