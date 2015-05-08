# Flashing Nexus (4) - Official ROM - Factory Reset

1. Get ROM [images](https://developers.google.com/android/nexus/images)
1. Install Android SDK -> Just Install Android Stuidio (or just SDK) [Android SDK](https://developer.android.com/sdk/index.html)
1. You will be prompted to install JDK 7 [JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)
1. Run SDK Manager (C:\Users\Admin\AppData\Local\Android\sdk) and install:
  1. Tools/Android SDK Tools
  1. Tools/Android SDK Platform-tools
  1. Tools/Android SDK Build-tools
  1. Extras/Google USB Driver
1. Phone -> Developer -> Allow USB debugging
1. Go to bootloader mode - shutdown phone and press volume-down+power together
1. Connect phone to pc with cable
1. Go to C:\Users\Admin\AppData\Local\Android\sdk\platform-tools
1. Unzip ROM content to this directory C:\Users\Admin\AppData\Local\Android\sdk\platform-tools
1. Run "fastboot devices" you should see your phone 
```bash
fastboot devices
```
1. if not:
  1. Go to device manager - you see Andoid? device
  1. Click update drivers -> select folder -> C:\Users\Admin\AppData\Local\Android\sdk\extras\google\usb_driver
  1. phone should now appear on "fastboot devices"
1. Run from the C:\Users\Admin\AppData\Local\Android\sdk\platform-tools (its ROM files that you unziped)  
```bash
flash-all.bat
```
1. Should factory reset to correct ROM

