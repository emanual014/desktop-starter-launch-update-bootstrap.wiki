На данной странице мы расскажем как создать установщик для вашего приложения под системы Linux, MacOS и Windows
# WINDOWS

### Подготовка

Для создания установщика под систему Windows мы будем использовать программу Nsis, которую можно загрузить по ссылке
[установить Nsis](https://nsis.sourceforge.io/Download).<br>
Дополнительно необходимо скачать 2 плагина [Inect](https://nsis.sourceforge.io/Inetc_plug-in) и [Nsis7z](https://nsis.sourceforge.io/Nsis7z_plug-in).<br> 
После чего нажать правой кнопкой мыши по архиву->Извлечь все..._>Выбрать директорию где установлен NSIS<br>
Пример готового скрипта с описанием можно загрузить по этой [ссылке](https://github.com/gdevby/starter-app/raw/master/example-compiled-app/example.7z)
### Создание
Теперь файл нужно скомпилировать, чтобы получить программу-инсталлятор. Для этого запускаем NSIS программу, выбираем пункт Compile NSIS Script, пункт меню File -> Load Script и выбираем файл  createExeWindows.nsis в директории exapmle разархивированного архива. После чего в директории example, появится файл с расширением .exe, имя которого определяется командой OutFile. Можете запустить его и проверить, все ли работает правильно.
# LINUX
Для создания deb пакета необходимо выполнить ряд действий. В данном примере не будут использоваться сторонние программы.<br>
В данном примере мы рассмотрим создание deb пакета с названием starter 
### Подготовка
Создать директорию проекта и переходим в неё при помощи команд: 
```
mkdir starter
cd starter
```
### Создание манифеста
Далее необходимо создать директорию в которой будем описывать пакет, поведение и зависимости.<br>
Создаем директорию DEBIAN, промежуточно создадим директорию для того чтобы файлы не путались с другими пакетами<br>
Выполним команду:
```
mkdir DEBIAN
cd DEBIAN
```
После чего создадим файл манифест в котором опишем неободимые данные, выполнив команду:
```
nano control
```
_Пример создердимого показан ниже<br>
Package: starter<br>
Version: 1.0<br>
Section: unknown<br>
Priority: optional<br>
Architecture: amd64<br>
Essential: no<br>
Installed-Size: 20<br>
Maintainer: example.com<br>
Description: Description application<br>_
<br>
_Так же поддерживаются скрипты, которые будут выполняться до/после установки/удаления пакета. Эти скрипты называются preinst, postinst, prerm и postrm<br>_
_preinst_ - выполняется перед установкой пакета<br>
_postinst_ - выполняется сразу после установки пакета<br>
_prerm_ - выполняется непосредственно перед удалением пакета<br>
_postrm_ - выполняется сразу после удаления пакета<br>
Далее необходимо создать скрипт который будет выполняться перед установкой пакета, для того чтобы установить jre необходимую для запуска приложения
```
nano preinst

``` 
И наполнить его следующим содержимым
```
sudo apt update
sudo apt install -y openjdk-8-jre
sudo apt --fix-broken install
```
Данный ряд команд позволяет обновить, установить и решить возникшие проблемы с установкой пакета openjdk-8-jre
### Структура файлов
Необходимо создать структуру проекта, аналогично которая будет в системе, выполняем команду:
```
cd ../
mkdir -p usr/games/starter
```
После чего необходимо поместить в директорию starter jar файл пускателя<br>
Так же необходимо создать ярлык запуска приложения. Выполняем команды
```
cd ../
mkdir share/application
mkdir share/icon
```
В директорию icon помещаем иконку будующего приложения<br>
Для создания самого ярлыка необходимо выполнить следующие команды
```
nano share/application/starter.desktop
```
После чего наполнить содержимым
```
[Desktop Entry]
Version=1.0
Name=BootstrapInstaller
Comment=Run launch
Exec=java -jar /usr/games/bootstrap/starter-core-1.912.jar
Icon=cem-game.png
Terminal=false
Type=Application
```
_*где_ <br>
<br>Version - версия
<br>Name - название ярлыка
<br>Comment - краткое описание ярлыка
<br>Exec - команда запуска приложения, после jar файлы можно указать аргументы запуска установщика. Полный список [аргументов](https://github.com/gdevby/desktop-starter-launch-update-bootstrap/blob/master/starter-core/README_RU.md)
<br>Icon - путь к иконке, указываем только название
<br>Terminal - значение отоброжать ли запуск прилодения в терминале
<br>Type - тип приложения
<br>На данном этапе создано содержимое будующего deb пакта<br>
### Создание
Теперь необходимо перейти в директорию в которой создан каталог starter и выполнить команду
```
dpkg-deb --build ./starter
```
После чего рядом с нашей директорий пакета появиться файл с таким же именем но с разширение .deb<br>
Запустить пакет можно 2 способами
1) Двойным нажатием па пакету, откроеться ui пакета с его описанием. Далее нажимаем на install и данный пакет начинает свою загрузку
_*при успешной установке пакета зеленая кнопка install измениться на красную uninstall_
2) При помощи терминала. Выполняем команду в директории где находиться deb пакет, либо указав полный путь:
```
sudo dpkg -i starter.deb
```
# MacOS
Для создания установщика необходимо чтобы была установлена java, т.к мы будем использовать утилиту javapackager<br>
_* на локальной машине должна быть установлена jdk, в jre данной утилиты нету<br>_
### Подготовка
Создать дирректорию проекта
```
mkdir starter
```
Далее необходимо поместить в директорию jar файл пускателя<br>
По умолчанию в виде значка используется чашка кофе, для добавления своего значка необходимо создать файл с расширение .icns и выполнить следующие команды:
```
  sips -z 100100 -p 150150 Example.png --out example-background.png
  mkdir Example.iconset
  sips -z 128128 example.png --out example.iconset / icon_128x128.png
  iconutil --convert icns example.iconset 
```
### Создание
4)Далее необходимо создать директорию пакета и при помощи javapackager создать установщик:
```
mkdir -p package/macosx
cp -v *.png *.icns package/macosx
jdk=$(/usr/libexec/java_home)
*java_home должна указывать на директорию jdk, по этому пути в директории bin должен присутствовать файл javapackager 
$jdk/bin/javapackager -deploy -native pkg -name Example \
   -BappVersion=1.0.0 -Bicon=package/macosx/Example.icns \
   -srcdir . -srcfiles jar-file-name.jar -appclass Main-class-in-jar \
   -outdir out -v
```
5)Если ошибок небыло то в директории deploy/bandle будет создан dmg файл<br>