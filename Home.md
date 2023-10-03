# Windows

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

# Mac OS

```bash
brew install simg2img
```

# Ubuntu

```bash
sudo apt install android-sdk-libsparse-utils
```