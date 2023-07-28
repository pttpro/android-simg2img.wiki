## Verify image type

```bash
file system.img
```

## Download android-simg2img source code

Dependencies:

  - `unzip`

```bash
wget https://github.com/anestisb/android-simg2img/archive/refs/heads/master.zip
unzip master.zip
cd android-simg2img-master
```

## Install android-simg2img on WSL

Dependencies:

  - `make`
  - `g++`
  - `libz-dev`

```bash
make
sudo mv simg2img img2simg /bin/
```

## Clean source code

```bash
cd
rm -r android-simg2img-master/ master.zip
```

## Convert Android sparse image to image

```bash
simg2img system.img system.ext4.img
```

## Allocate more space for modifications

```bash
fallocate -l XG system.ext4.img
resize2fs system.ext4.img XG
```

## Mount image

```bash
sudo mount -t ext4 -o loop system.ext4.img /mnt/wsl
sudo umount /mnt/wsl
```

## Shrink image and check for errors

```bash
e2fsck -yf system.ext4.img
resize2fs -M system.ext4.img
```

## Convert back to Android sparse image

```bash
img2simg system.ext4.img system.img
```