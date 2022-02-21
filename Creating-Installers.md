На данной странице мы расскажем как создать установщик для вашего приложения под системы Linux, MacOS и Windows
# WINDOWS

### Подготовка

Для создания установщика под систему Windows мы будем использовать программу Nsis, которую можно загрузить по ссылке
[установить Nsis](https://nsis.sourceforge.io/Download).<br>
Дополнительно необходимо скачать 2 плагина [Inect](https://nsis.sourceforge.io/Inetc_plug-in) и [Nsis7z](https://nsis.sourceforge.io/Nsis7z_plug-in).<br> 
После чего нажать правой кнопкой мыши по архиву->Извлечь все..._>Выбрать директорию где установлен NSIS<br>
Загружаем готовый архив который содержит скрипт и иконку по [ссылке](https://github.com/gdevby/starter-app/raw/master/example-compiled-app/example.7z) и разархивируем его.<br>

### Создание
Теперь файл нужно скомпилировать, чтобы получить программу-инсталлятор. Для этого запускаем NSIS программу, выбираем пункт Compile NSIS Script, пункт меню File -> Load Script и выбираем файл  createExeWindows.nsis из архива выше который в директории example. После чего в директории example, появится файл с расширением .exe, имя которого определяется командой OutFile. Можете запустить его и проверить, все ли работает правильно.
# LINUX
Данная инструкция создавалась для ОС Ubuntu. Для создания deb пакета необходимо выполнить ряд действий. В данном примере не будут использоваться сторонние программы.<br>
### Подготовка
Для начала необходимо загрузить и распаковать архив по [ссылке](http://https://github.com/gdevby/starter-app/raw/master/example-compiled-app/bootstrapinstaller.zip) с готовой структурой которую вы можете изменить по своему желанию <br>

**Описание иерархии приложения**<br>
1) _bootstrapinstaller_

Данная директория описывает логику пакета.  

2) _DEBIAN_

Данная директория содержит файл манифест _control_ с минимальным набором параметров.<br>
<br>
_Package - имя пакета;<br>
Version - версия программы в пакете, будет использована при обновлении пакета<br>
Section - категория пакета, позволяет определить зачем он нужен<br>
Priority - важность пакета, для новых пакетов, которые ни с чем не конфликтуют обычно прописывают optional, кроме того доступны значения required, important или standard<br>
Depends - от каких пакетов зависит ваш пакет, он не может быть установлен, пока не установлены эти пакеты<br>
Recommends - необязательные пакеты, но тем не менее они обычно устанавливаются по умолчанию в apt<br>
Conflicts - пакет не будет установлен, пока в системе присутствуют перечисленные здесь пакеты<br>
Architecture - архитектура системы, в которой можно установить этот пакет, доступные значения: i386, amd64, all, последнее означает, что архитектура не имеет значения<br>
Installed-Size - общий размер программы после установки<br>
Maintainer - указывает кто собрал этот пакет и кто отвечает за его поддержку_<br>
<br>
Так же в этой диретория могут распологаться скрипты, которые будут выполняться до/после установки/удаления пакета. Эти скрипты называются preinst, postinst, prerm и postrm_<br>
_preinst_ - выполняется перед установкой пакета<br>
_postinst_ - выполняется сразу после установки пакета<br>
_prerm_ - выполняется непосредственно перед удалением пакета<br>
_postrm_ - выполняется сразу после удаления пакета<br>

3) _usr/games/bootstrap_

Данная иерархия повторяет структуру пакета , в конечной директории храниться jar файл пускателя

4) _usr/share/applications_ 

Содержит ярлык для запуска приложения. После установки пакета ярлык автоматически отобразиться в _Show Application_<br>
Описание полей ярлыка<br>
<br>Version - версия
<br>Name - название ярлыка
<br>Comment - краткое описание ярлыка
<br>Exec - команда запуска приложения, после jar файлы можно указать аргументы запуска установщика. Полный список [аргументов](https://github.com/gdevby/desktop-starter-launch-update-bootstrap/blob/master/starter-core/README_RU.md)
<br>Icon - путь к иконке, указываем только название
<br>Terminal - значение отоброжать ли запуск прилодения в терминале
<br>Type - тип приложения
<br>
Так же необходимо в конце Exec указать аргументом _-uriAppConfig_ указать URI по которому доступен appConfig.json. Например 
```
Exec=java -jar /usr/games/bootstrap/starter-core-1.912.jar -uriAppConfig http://localhost:81/starter-app  
```
5) _usr/share/icons_

Содержит иконку ярлыка имя который указано в поле ярлыка _Icon_.

### Создание
Теперь необходимо перейти в директорию в которой создан каталог _bootstrapinstaller_ и выполнить команду
```
dpkg-deb --build ./bootstrapinstaller
```
После выполнения данной команды появиться файл с таким же именем но с разширение .deb<br>
Данный файл необходимо поместить на сервер.<br>
Далее необходимо открыть терминал и выполнить команду
```
nano installDebPackage.sh
```
И наполнить её следующим содержимым
```
# обновление базы пакетов
sudo apt update
# установка пакета который содержит jre для запуска 
sudo apt install -y openjdk-8-jre
# исправляет битые пакеты в случае возникновения проблем с установкой пакета
sudo apt --fix-broken install
# загрузка скрипта, после команды wget необходимо указать URI где храниться deb пакет
wget https://raw.githubusercontent.com/gdevby/starter-app/master/example-compiled-app/os_installer/bootstrapinstaller.deb
# установка прав чтения
sudo chmod +x bootstrapinstaller.deb
# запуск установки пакета
sudo dpkg -i bootstrapinstaller.deb
# удаление пакета после его установки
sudo rm bootstrapinstaller.deb
```  
После чего так же поместить данный скрипт на сервер<br> 

### Запуск
Для запуска и установки пакета необходимо выполнить команду
```
wget https://raw.githubusercontent.com/gdevby/starter-app/master/example-compiled-app/os_installer/installDebPackage.sh -O - | sh
```
_* wget указав расположение скрипта на вашем сервере_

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
4)Далее необходимо создать директорию пакета и при помощи javapackager создать установщик следующими командами:
```
mkdir -p package/macosx
cp -v *.png *.icns package/macosx
jdk=$(/usr/libexec/java_home)
$jdk/bin/javapackager -deploy -native pkg -name Example \
   -BappVersion=1.0.0 -Bicon=package/macosx/Example.icns \
   -srcdir . -srcfiles starter-core-1.912.jar -appclass by.gdev.Main \
   -outdir out -v
```
*java_home должна указывать на директорию jdk, по этому пути в директории bin должен присутствовать файл javapackager <br>
5)Если ошибок небыло то в директории deploy/bandle будет создан dmg файл<br>