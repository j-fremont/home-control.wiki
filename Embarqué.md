Voir https://hechao.li/2021/12/20/Boot-Raspberry-Pi-4-Using-uboot-and-Initramfs/.

## Toolchain

```
./boostrap
```

> Il manque autoreconf. L'installer avec :
> ```
> sudo apt-get install autoconf
> ```

```
echo $PWD
./configure --prefix=${PWD}
```

> Il manque un compilateur C++.
> ```
> configure: error: C compiler cannot create executables
> ```
> L'installer avec.
> ```
> sudo apt install gobjc++
> ```
> Il manque ensuite makeinfo, help2man, libtool & ncurses.
> ```
> sudo apt install texinfo
> sudo apt install help2man
> sudo apt install libtool-bin libtool-doc
> sudo apt install ncurses-dev
> ```

```
make
make install
export PATH="${PWD}/bin:${PATH}"
```

```
ct-ng aarch64-rpi4-linux-gnu
ct-ng build
```

> no usable python found.
> ```
> sudo apt install python-dev-is-python3
> ```

## Bootloader

```
git clone https://source.denx.de/u-boot/u-boot.git
...
make
```

> openssl/evp.h: Aucun fichier ou dossier de ce nom
> ```
> sudo apt install libssl-dev
> ```

Pour récupérer bootcode.cin et start.elf.

```
git clone https://github.com/raspberrypi/firmware.git
```


