# Lenovo Yoga Tab (2025) / Xiaoxin Pad Pro GT 11.1 (TB710FU, topaz) kernel prebuilts

All files come from the stock `TB710FU_ROW_OPEN_USER_Q00019.0_A16_ZUI_17.5.04.082_ST_260817`
firmware (ROW 082), laid out like `lenovo-sm8650/android_device_lenovo_lapis-kernel`.

- `prebuilt/kernel`: the stock GKI kernel from boot.img,
  `6.1.157-android14-11-g82d681c9b06b-ab14634535`. The vendor modules are built
  against this kernel, so it is used as is until a matching source build exists.
- `dtb/pineapple.dtb`: the vendor_boot dtb. The six `region_country = "ROW"`
  strings are changed to "PRC", matching a PRC board running the ROW firmware
  (byte-identical to the vendor_boot_a installed by LTBox on the device).
- `dtbo.img`: stock dtbo.
- `modules/vendor_boot/`, `modules/vendor_dlkm/`: vendor kernel modules and
  their load lists (vendor ramdisk and vendor_dlkm of ROW 082).
- `modules/system_dlkm/`: the stock GKI modules of system_dlkm (signed by
  Google's GKI build), used with the prebuilt kernel.
