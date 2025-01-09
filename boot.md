
Sur Raspberry.

Dans /boot.
+ bootcode.bin
+ *.elf (Executable and Linkable Format)

```
readelf start.elf
```

+ Swicth on.
+ 1st stage = firmware in SoC.
+ 2nd stage = bootcode.bin lance start.elf ou un autre bootloader

start.elf lance le kernel, se base sur les .dtb

# Device tree



# Sources
