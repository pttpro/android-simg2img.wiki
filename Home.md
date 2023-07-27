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

## Mount image

```bash
sudo mount -o loop,rw,sync system.ext4.img /mnt/wsl
sudo umount /mnt/wsl
```

## Convert back to Android sparse image

```bash
img2simg system.ext4.img system.img
```