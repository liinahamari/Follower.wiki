```adb push <FILE_FROM_COMPUTER> <LOCATION_ON_DEVICE>```

```adb pull /sdcard/DCIM/Camera/photo.jpg photo.jpg```

**Making screenshot**
```
adb shell screencap /sdcard/screenshot.png

adb pull /sdcard/screenshot.png

adb shell rm /sdcard/screenshot.png
```

**Tapping power button**
```
adb shell input keyevent 26
```


-- [adb-sync](https://raw.githubusercontent.com/google/adb-sync/master/adb-sync) --

```adb‐sync ~/Music/ /sdcard/Music```

**Sync with deleting file those been deleted on PC**
```
adb‐sync ‐‐delete ~/Music/ /sdcard/Music
```

**Reverse sync (from device to PC)**
```
adb‐sync ‐‐reverse /sdcard/Download/ ~/Downloads
```
-- /adb-sync --