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
> Il manque ensuite makeinfo, help2man, libtool.
> ```
> sudo apt-get install texinfo
> sudo apt-get install help2man
> sudo apt-get install libtool
> ```


