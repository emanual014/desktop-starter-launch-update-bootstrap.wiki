В данном разделе будет описаны шаги которые помогут создать конфиг файлы для запуска вашего будущего приложения<br>
<br>
Для начала необходимо загрузить основной и тестовый проект
```
git clone https://github.com/gdevby/desktop-starter-launch-update-bootstrap.git
git clone https://github.com/gdevby/starter-app.git
```
Переходим в директорию и собираем проект
```
cd desktop-starter-launch-update-bootstrap 
mvn clean install
```
После чего необходимо перейти в директорию config-generator для создания конфигов
```
cd config-generator
``` 
Данный модуль поддерживает ряд аргументов с помощью которых можно настроить приложения под себя, с полным списком аргументов можно ознакомиться [README.md](https://github.com/gdevby/desktop-starter-launch-update-bootstrap/blob/master/config-generator/README.md) и [README_RU](https://github.com/gdevby/desktop-starter-launch-update-bootstrap/blob/master/config-generator/README_RU.md)
После чего запустим исполняемый jar файл при помощи команды
```
java -jar target/config-generator-1.912.jar --url http://localhost:81/
``` 
В данном примере мы указали что наши конфиги будут доступны по адресу _http://localhost:81/_. <br>
После чего в корне проекта _config-generator_ появиться директория _jvms_ которая хранит конфиги сгенирированной jre. <br>
Внутри директории  _target/out_ будет находиться каталог _bootstrap_ (или другим именем которое вы укажите) с файлами конфигурации приложения.<br>
После чего необходимо переместить директории  _jvms_ и директорию _bootstrap_ на сервер для дальнейшей загрузки, так же необходимо создать директорию _jre_default_ поместить туда все jre для загрузки и запуска приложения.<br> 
Пример того как должна выглядеть структура на сервере можно перейдя по [ссылке](https://github.com/gdevby/starter-app/tree/master/example-compiled-app/server). 
Так же необходимо добавить в директорию <i>bootstrap</i>  скомпелированый jar файл для запуска приложения из директории <i>starter-core/target/starter-core-1.912.jar</i>

Приступить к загрузке и запуску нашего прилодения можно двумя способами:<br>
1)Установщик. Узнать как создать установщик под вашу ОС можно в разделе **Creating Installers**<br>
2)Starter-core. Для этого необходимо перейти в директорию starter-core и выполнить команду
```
java -jar target/starter-core-1.912.jar -uriAppConfig http://localhost:81/starter-app
```
_starter-app имя вашего приложения которое вы указали при генерации конфигов. По умолчанию установлено starter-app_
<br>






