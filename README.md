### Device specific configuration to build TWRP for RK3588 & Rk3566

***

### How to build (Ubuntu 22.04 LTS):

1. Establish [Android build environment](https://source.android.com/docs/setup/start/requirements).

2. Initialize repo:

```
repo init -u https://github.com/minimal-manifest-twrp/platform_manifest_twrp_aosp.git -b twrp-11 --depth=1
curl -o .repo/local_manifests/manifest_rk_opi.xml -L https://raw.githubusercontent.com/dvab-sarma/rockchip_twrp_manifest/twrp-11/manifest_rk_opi.xml --create-dirs
repo sync
```

3. Compile:

```
. build/envsetup.sh
lunch twrp_opi-eng
make ramdisk-recovery -j$(nproc)
```

4. Convert .img to uRecovery for U-Boot

copy the ramdisk-recovery.img from the out/target/product/opi to somewhere safe & Run this command - 


```
mkimage -A arm -T ramdisk -C none -n uRamdisk -d ramdisk-recovery.img uRecovery
```
And copy the generated uRecovery into the boot partition of the device.


Credits - 
This project has been ported onto Rockchip devices, from the twrp-raspberry project. A Huge thanks for twrp-raspberry team.

