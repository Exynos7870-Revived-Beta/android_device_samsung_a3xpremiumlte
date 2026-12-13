# TWRP for the Samsung Galaxy J7 2016

TWRP device tree for Samsung Galaxy J7 2016 (`a3xpremiumlte`), based on the TWRP AOSP 12.1 manifest.

## Build
```bash
source build/envsetup.sh
lunch twrp_a3xpremiumlte-eng
mka recoveryimage
```
The recovery image is `out/target/product/a3xpremiumlte/recovery.img`.
