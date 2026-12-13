# Introduction

Audio-keepawake is a program that periodically plays inaudible sounds in the low-frequency range. The purpose of the application is to keep audio devices active and running that would otherwise go into standby. In particular, KRK ROKIT 5 studio monitors have this annoying and impossible to disable standby feature that makes them automatically turn off unless a loud sound is played once in a while. This application ensures the speakers stay on while the PC is running.

This application is a GUI-less cross-platform implementation of [Rokit Monitor Anti Standby (RMAS)](https://janeisklar.net/2018/10/03/rokit-krk-auto-standby-deactivation-with-software/).

# How to use

On Ubuntu or Debian releases that provide `libsdl3-dev`, install the build tools and SDL3 development libraries:

```sh
sudo apt update
sudo apt install build-essential cmake libsdl3-dev
```

Before building, set `dev_name` in [src/main.c](src/main.c) to the exact name of the playback device you want to keep awake. You can also change `callback_delay_ms`, the interval between sounds (20 minutes by default).

From the repository root, generate the Makefile with CMake and build the application:

```sh
cmake -B build
make -C build
```

To run it in the foreground:

```sh
./build/audio-keepawake
```

Alternatively, on systems using systemd, run the installer from the repository root **without sudo**. It installs the binary for your user and enables and starts the user service:

```sh
./install.sh
systemctl --user status audio-keepawake.service
```
