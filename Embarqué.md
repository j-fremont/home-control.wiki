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

> ```
> configure: error: C compiler cannot create executables
> ```


