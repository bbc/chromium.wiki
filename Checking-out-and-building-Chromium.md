This document contains instructions for building PX-specific versions of Chromium. You will need a general knowledge of the normal build process and should familiarise yourself with the [official Chromium instructions](https://chromium.googlesource.com/chromium/src/+/master/docs/linux/build_instructions.md) first. 

## Setting up the environment
Before you start, you should have set up your environment and installed `depot_tools`. For recommendations on setting up a development environment, [see Confluence](https://confluence.dev.bbc.co.uk/display/PLATFORMEX/Chromium+development+environment).

## Get the code
### Fetch
In order to set up your build environment correctly, we will first need to use the `fetch` command from `depot_tools`. This will check out the official repository (not this one), but will also perform some other necessary setup steps. You can perform a shallow fetch to speed up the process, as you may not need the full history of the official repo:
```shell
/path/to/chromium $ fetch --nohooks --no-history chromium
```

### Check out `bbc/chromium`
Once `fetch` completes, we need to add `bbc/chromium` as a remote repository. You can name the remote whatever you like, but we will use `bbc` in this case:
```shell
/path/to/chromium/src $ git remote add bbc https://github.com/bbc/chromium.git
/path/to/chromium/src $ git remote -v
bbc	https://github.com/bbc/chromium.git (fetch)
bbc	https://github.com/bbc/chromium.git (push)
origin	https://chromium.googlesource.com/chromium/src.git (fetch)
origin	https://chromium.googlesource.com/chromium/src.git (push)
```
We can now check out our desired branch/tag. In this case, we'll check out the `px-rpi` branch from our new `bbc` remote:
```shell
/path/to/chromium/src $ git fetch bbc
/path/to/chromium/src $ git checkout bbc/px-rpi
```
To download components necessary to build the Ozone platform, we will need to add `target_os=["chromeos"]` to our `.gclient` file:
```shell
/path/to/chromium $ echo 'target_os=["chromeos"]' >> .gclient
```
We can now run `gclient sync`, which will synchronise the main repository and all dependencies. Again, you can perform a shallow synchronisation if you don't need the full repo history:
```shell
/path/to/chromium $ gclient sync --shallow --no-history
```

### Sysroot
You may use the sysroots provided by Chromium using `install-sysroot.py`. For example, a Debian ARM sysroot:
```shell
/path/to/chromium/src $ sudo ./build/linux/sysroot_scripts/install-sysroot.py --arch=arm
```
Building V4L2 support for the Raspberry Pi requires a custom sysroot hosted in [`bbc/raspbian_arm-sysroot`](https://github.com/bbc/raspbian_arm-sysroot/):
```shell
/path/to/chromium/src/build/linux $ git clone https://github.com/bbc/raspbian_arm-sysroot.git
/path/to/chromium/src/build/linux/raspbian_arm-sysroot $ git checkout v4l2
```

### minigbm
If building for the Raspberry Pi, you may need to check out `bbc/minigbm`. E.g. for Chromium v88, check out the `px-rpi-v88` branch:
```shell
/path/to/chromium/src/third_party/minigbm/src $ git remote add bbc https://github.com/bbc/minigbm.git
/path/to/chromium/src/third_party/minigbm/src $ git fetch bbc
/path/to/chromium/src/third_party/minigbm/src $ git checkout bbc/px-rpi-v88
```
When next running `gclient sync`, you may need to stash changes to minigbm, or check out `bbc/minigbm` again. Alternatively, try altering the configuration in `//.gclient_entries`.

**N.B.: The current release, v89, does not require any modifications to minigbm as all changes have been merged upstream. You can leave the `src/third_party/minigbm` directory as-is.**

## Install build dependencies
We now need to run `install-build-deps.sh` to ensure our build machine has all the necessary dependencies. If building for the Raspberry Pi, you will need to install the additional ARM dependencies:
```shell
/path/to/chromium/src $ sudo ./build/install-build-deps.sh --arm
```
Use the `--no-chromeos-fonts` flag if there are errors installing Chrome OS fonts, they are not needed.

If automating builds with Docker, you may run into problems with the Snap store, and should [remove the Snapcraft dependency](https://github.com/bbc/px-chromium-jenkins/wiki#installing-build-dependencies).

## Run hooks
Now we have everything we need to build Chromium, we need to run hooks before we move on:
```shell
/path/to/chromium/src $ gclient runhooks
```

## Configure output
Here is where we need to generate our output directory(ies) with `gn gen`/`gn args`. Pre-configured `args.gn` files are stored in [`bbc/px-chromium-out`](https://github.com/bbc/px-chromium-out), and can be generated like so:
```shell
/path/to/chromium/src $ git clone https://github.com/bbc/px-chromium-out.git out
/path/to/chromium/src $ gn gen out/Ozone_ARM_RPi_Release
```

## Build
That's it! You can now run `autoninja` for your configuration/target.