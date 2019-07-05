brew cask uninstall java # uninstall java9

brew tap caskroom/versions

brew cask install java8 # install java8

touch ~/.android/repositories.cfg # without this file, error will occur on next step

brew cask install android-sdk

https://dzone.com/articles/accessing-local-name-based

Скачиваем образ андроида x86 Atom. Образы Google Play не подойдут, т.к. они не предоставляют root.

создаем новый эмулятор на базе образа x86 Atom. Запускаем эмулятор в терминале 

`emulator @avd -writable-system`

`adb root`

`adb remount`

`adb shell`

echo '10.0.2.2 host.docker.internal'>>/etc/hosts

После таких действий все запросы к host.docker.internal полетят на localhost компьютера.