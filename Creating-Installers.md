На данной странице мы расскажем как создать установщик для вашего приложения под системы Linux, MacOS и Windows
# WINDOWS
Для создания установщика под систему Windows мы будем использовать программу Nsis, которую можно загрузить по ссылке
[установить Nsis](https://nsis.sourceforge.io/Download).<br>
Дополнительно необходимо скачать 2 плагина [Inect](https://nsis.sourceforge.io/Inetc_plug-in) и [Nsis7z](https://nsis.sourceforge.io/Nsis7z_plug-in)<br>
Далее необходимо создать файл конфигурации с расширением .nsis в котором и будет описан скрипт.<br>
Пример скрипта:
```
;Поддержка юникода
Unicode True 
;Подключение макросов для облегченя работы, подробнее можно узнать найдя эти файлы и проситав описание
!include x64.nsh 
!include "MUI2.nsh"
;Название инсталлятора.
Name "Bootstrap" 
; Файл для записи. Это имя будет иметь наш инсталлятор
Outfile "BootstrapInstaller.exe"
;Отображения хода установки программы 
ShowInstDetails show
;Запуск приложения от имени администратора
RequestExecutionLevel admin
;Глобальные переменные
Var JAR_FILE
Var JRE_x64
Var JRE_x32
;Команда InstallDir определяет директорию для установки программы. Путь записывается в переменную $INSTDIR. Сюда будем устанавливать нашу 
программу
InstallDir "$ProgramFiles64\Bootstrap"
;Иконка установщика
!define MUI_ICON "icon.ico"
;Функции из MUI2.nsh которые могут выполнить ряд действий после установки 
!define MUI_FINISHPAGE_RUN
!define MUI_FINISHPAGE_RUN_CHECKED
!define MUI_FINISHPAGE_RUN_FUNCTION runApp
!define MUI_FINISHPAGE_SHOWREADME ""
!define MUI_FINISHPAGE_SHOWREADME_CHECKED
;Набор макросов 
!insertmacro MUI_PAGE_DIRECTORY
!insertmacro MUI_PAGE_INSTFILES
!insertmacro MUI_PAGE_FINISH
!insertmacro MUI_LANGUAGE English
!insertmacro MUI_LANGUAGE Russian>
;Функция которая будет вызвана перед основным блоком. В этой функции мы присвоим значения выше объявленным переменным и определим директорию для установки по умолчанию
Function .onInit
 SectionSetSize "" 300000
;Указываем расположение jar файла
 StrCpy $jar_file "https://github.com/gdevby/starter-app/raw/master/example-compiled-app/server/starter-core-1.912.jar"
;Указываем расположение zip архива для 64 разрядной операционной системы
 StrCpy $jre_x64 "https://github.com/gdevby/starter-app/raw/master/example-compiled-app/jre_for_installer/jre-8u281-windows-x64.7z" 
;Указываем расположение zip архива для 32 разрядной операционной системы
 StrCpy $jre_x32 "https://github.com/gdevby/starter-app/raw/master/example-compiled-app/jre_for_installer/jre-8u281-windows-i586.7z" 
;Исходя из разрядности операционной системы определяем директорию для установки по умолчанию
	${if} ${RunningX64}
 	 StrCpy $InstDir "$ProgramFiles64\Bootstrap"
	${Else}
  	StrCpy $InstDir "$ProgramFiles\Bootstrap"
	${EndIf}
FunctionEnd
;Главный логический блок или секция
Section 
;Установка директории загрузки
	SetOutPath "$INSTDIR"
	DetailPrint "install directory is $INSTDIR"
        ;Вызов метода на удаление старых файлов которые были до этого установлены, при желании можно удалить вызов этого метода.
	Call removeApp
        ;Создаем недостающие пути для нашего приложения
	CreateDirectory $INSTDIR
        ;Устанавливаем иконку
	File icon.ico
;Логический оператор if else для проверки разрядности операционной системы
${if} ${RunningX64} //
;Используем плагин Inetc для того чтобы загрузить файлы по urn jar файл и jre для запуска jar файла. Так же обрабатываем возникшие ошибки
	inetc::get /caption "downloading files" /popup "" "$JRE_x64" "$INSTDIR\jre-8u281-windows.7z" "$JAR_FILE" "$INSTDIR\starter-core.jar" /END
	Pop $0
	DetailPrint "downloaded code is $0" 
	StrCmp $0 "OK" +3
		MessageBox MB_OK "Coudn't download file , write please us to https://vk.com/cem_game"
		Return
${Else}
	inetc::get /caption "downloading files" /popup "" "JRE_x32" "$INSTDIR\jre-8u281-windows.7z" "jar_file" "$INSTDIR\starter-core.jar" /END
	Pop $0
	DetailPrint "downloaded code is $0" 
	StrCmp $0 "OK" +3
		MessageBox MB_OK "Coudn't download file , write please us to https://vk.com/cem_game"
		Return
${EndIf}
        ;отображение распоковки архива
	DetailPrint "unzip"
        ;Распаковка архива при помощи плагина Nsis7z
	Nsis7z::Extract "$INSTDIR\jre-8u281-windows.7z"
        ;Удаляем загруженный архив т.к он распокаван больше не нужен
	Delete "$INSTDIR\jre-8u281-windows.7z" 
        ;Определение пути куда будет установлено приложение
	SetOutPath "$APPDATA\Gdev"
        ;Создание ярлыка запуска приложения. Установщие поддерживает ряд [аргументов] (https://github.com/gdevby/desktop-starter-launch-update-bootstrap/blob/master/starter-core/README_RU.md) которые вы можете изменить под себя 
	CreateShortcut "$desktop\Bootstrap.lnk" "$INSTDIR\jre1.8.0_281\bin\java.exe" '-jar "$INSTDIR\starter-core.jar"' "$INSTDIR\icon.ico" 0 
	SetOutPath $INSTDIR
	#uninstall
	;Создание uninstall.exe для удаления приложения
	WriteUninstaller "$INSTDIR\uninstall.exe"
	CreateShortcut "$SMPROGRAMS\BootstrapUninstall.lnk" "$INSTDIR\uninstall.exe"
SectionEnd
;Секция для удаления файлов программы
Section "uninstall"
	Delete "$desktop\Bootstrap.lnk"
	Delete "$SMPROGRAMS\BootstrapUninstall.lnk"
	Delete "$INSTDIR\starter-core.jar"
	Delete "$INSTDIR\autostart.file.flag.txt"	
	Delete "$INSTDIR\uninstall.exe"	
	Delete "$INSTDIR\icon.ico"
	Delete "$INSTDIR"	

	RMDir /r "$APPDATA\Gdev"
	RMDir /r "$INSTDIR\jre1.8.0_281"
SectionEnd
;Функия для запуска приложения после установки
Function runApp
  StrCpy $0 '"$INSTDIR\jre1.8.0_281\bin\javaw.exe" -jar "$INSTDIR\starter-core.jar"'
  SetOutPath "$APPDATA\Gdev"
  Exec $0
FunctionEnd
;Функия которую мы вызываем перед началом установки
Function removeApp
	RMDir /r "$INSTDIR\jre1.8.0_281"
	Delete "$desktop\Bootstrap.lnk"
	Delete "$SMPROGRAMS\BootstrapUninstall.lnk"
	Delete "$INSTDIR\starter-core.jar"	
	Delete "$INSTDIR\uninstall.exe"	
	Delete "$INSTDIR\icon.ico"	
	RMDir /r "$APPDATA\Gdev"
	Delete "$APPDATA\Microsoft\Windows\Start Menu\Programs\Startup\Bootstrap.lnk"
FunctionEnd
```
Теперь файл нужно откомпилировать, чтобы получить программу-инсталлятор. Для этого запускаем NSIS, выбираем пункт меню File -> Load Script и открываем наш файл  с расширением .nsis. Если вы нигде не допустили ошибок, то в том же каталоге, где у вас находится скрипт, появится файл с расширением .exe, имя которого определяется командой OutFile. Можете запустить его и проверить, все ли работает правильно.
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
Данный ряд команд позволяет обновить, установить решить проблемы с установкой пакета openjdk-8-jre
### Структура файлов
Необходимо создать структуру проекта, аналогично которая будет в системе, выполняем команду:
```
cd ../
mkdir -p usr/games/starter
```
После чего необходимо поместить в директорию starter скомпелированный jar файл<br>
Так же по желанию можно создать ярлык запуска приложения. Выполняем команды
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
Далее необходимо поместить jar файл в директорию<br>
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