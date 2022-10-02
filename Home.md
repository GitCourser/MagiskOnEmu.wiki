Welcome to MagiskOnNox Wiki.

## Introduction

Magisk doesn't official support installing on Android on PC becuase Android on PC usually doesn't have "boot image", but you may have not known that you could install Magisk on Android on PC even you can install it into "/system". Actualy you don't even need boot image to be able to install Magisk. Almost Emulator (Android 9 and lower) have shipped with ramdisk. We can also patch ramdisk instead to Magisk become more hidden

### Things Magisk can do but other root method can't:
- **Magic Mount (modules)**: Replace/Add system files without actually modify system partition, so easy to revert changes
- **resetprop**: Replace any properties include read-only system properties (start with "ro.")
- **Boot script**: 
  - Post-fs-data: run before zygote start and after data has been decryptd and mounted.
  - late_start service: After post-fs-data jobs are completed, zygote has started from here
- **Custom Sepolicy**: inject custom sepolicy patches
- **Zygisk**: inject codes into every app process
