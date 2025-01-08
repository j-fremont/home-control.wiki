
# Creating the file

```
dd if=/dev/zero of=myfs.img bs=1M count=100
```

# Creating the filesystem

```
sudo mkfs.ext4 myfs.img
```

# Loop device

```
sudo losetup -f myfs.img
```

# Mouting the loop device

```
mkdir /mnt/myfs
sudo mount /dev/loop1 /mnt/myfs
```

# Sources
+ https://www.baeldung.com/linux/filesystem-in-a-file
