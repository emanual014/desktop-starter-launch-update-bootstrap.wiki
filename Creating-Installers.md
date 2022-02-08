На данной старнице описано поэтапное создание установщиков для вашего приложения
# Linux
Для создания собственного deb пакета необходими выполнить следующие действия:
Нa примере будем расматривать создание deb пакета под название starter 
1. Создать директорию пакета при помощи команды. Именно starter будет называться созданный пакет: 
<br><b>mkdir starter</b>. 
1. Переходим в директорию пакета: 
<br><b>cd starter</b>
1. После чего создаем директорию DEBIAN в которой будет находится конфигурация текущего пакета: 
<br><b>cd DEBIAN<b>
1. Далее необходимо создать манифест пакета, выполняем команду: 
<br><b>nano control</b> 
<br><i>*Расширение файла не указывается</i> 
<br>И заполняем манивест своими данными, например
<br><i>Package: starter</i>
<br><i>Version: 1.0</i>
<br><i>Section: unknown</i>
<br><i>Priority: optional</i>
<br><i>Architecture: amd64</i>
<br><i>Essential: no</i>
<br><i>Installed-Size: 20</i>
<br><i>Maintainer: example.com</i>
<br><i>Description: Description application</i>
1. Далее нам необходимо создать структуру проекта, аналогично которая будет в нашей системе, выполняем команду: 
<br><b>mkdir -p usr/games/starter</b>
1. После чего необходимо поместить все файлы необходимые для пакета в только что созданную директорию starter, именно эти файлы и будут находиться в deb пакете
<br>На данном этапе создано содержимое будующего deb пакта
<br>Деб пакеты поддерживают скрипты, которые будут выполняться до/после установки пакета. Эти скрипты называются <i>preinst, postinst, prerm и postrm</i>.
<br><i>preinst</i> - выполняется перед установкой пакета
<br><i>postinst</i> - выполняется сразу после установки пакета
<br><i>prerm</i> - выполняется непосредственно перед удалением пакета
<br><i>postrm</i> - выполняется сразу после удаления пакета
1. Теперь необходимо собрать настроенный пакет при помощи команды <>dpkg-deb --build ./starter
<br>После чего рядом с нашей директорий пакета появиться файл с таким же именем но расширение deb
<br>Запустить данный пакет можно 2 способами:
# MacOS
Данный способ использует утилиту Java Packager
<br>Для создания dmg образа необходимо выполнить следующие шаги:
1. Создать дирректорию проекта
1. Поместить jar файл проекта
1. По умолчанию в виде значка используется чашка кофе, для добавления своего значка необходимо создать файл с расширение <i>.icns</i> и выполнить следующие команды:
<br><b>sips -z 100100 -p 150150 Example.png --out Example-background.png</b>
<br><b>mkdir Example.iconset</b>
<br><b>sips -z 128128 Example.png --out Example.iconset / icon_128x128.png</b>
<br><b>iconutil --convert icns Example.iconset</b>
1. Далее необходимо создать директорию пакета и при помощи javapackager создать установщик:
<br><b>mkdir -p package/macosx</b>
<br><b>cp -v *.png *.icns package/macosx</b>
<br><b>jdk=$(/usr/libexec/java_home)</b>
<br></>*java_home должна указывать на директорию jdk, по этому пути в директории bin должен присутствовать файл javapackager <i>
<br><b>$jdk/bin/javapackager -deploy -native pkg -name Example \
   -BappVersion=1.0.0 -Bicon=package/macosx/Example.icns \
   -srcdir . -srcfiles jar-file-name.jar -appclass Main-class-in-jar \
   -outdir out -v</b>
<br>После чего в директории deploy/bandle будет находиться созданный dmg файл
# Windows
789
<p align="center">Пример текста</p>
