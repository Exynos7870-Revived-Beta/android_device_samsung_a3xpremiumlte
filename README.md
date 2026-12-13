# OrangeFox for the Samsung Galaxy Feel (SC-04J)

OrangeFox device tree for Samsung Galaxy Feel (SC-04J) (`a3xpremiumlte`, Exynos 7870), based on Android 12.1.

## Build
```bash
source build/envsetup.sh
lunch twrp_a3xpremiumlte-eng
mka recoveryimage
```
The recovery image is `out/target/product/a3xpremiumlte/recovery.img`.
