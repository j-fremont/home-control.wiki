Voir https://hechao.li/2021/12/20/Boot-Raspberry-Pi-4-Using-uboot-and-Initramfs/.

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
make
make install
export PATH="${PWD}/bin:${PATH}"
```



