## adb.
_можно найти в `$androidsdk/platform-tools/$version/`_

1. `adb shell am instrument` - справка по командам работы с запуском приложения.
2. `adb shell dumpsys package TransportSystems.Frontend.MobileApp.Droid.Tests` - дамп пакета

## aapt.
_можно найти в `$androidsdk/build-tools/$version/`_

1. `aapt d permissions /path/to/com.your.package.apk` - отображает список permissions для апк.


## Заметки

`$androidsdk` для Mac - `/Users/$user/Library/Developer/Xamarin/android-sdk-macosx`