В данном разделе будет описаны шаги которые помогут создать конфиг файлы для запуска вашего приложения<br>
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
После чего появятся две директории:
1) _jvms_ в корне проекта _config-generator_, которая хранит конфиги сгенирированных jre. <br>
2) _target/out/starter-app_ (или другим именем которое вы укажите), содержит файлы конфигурации вашего дэсктоп приложения.<br>

Для загрузки файлов конфигурации на сервер необходимо:
1) Скопировать директорию _starter-app_ на сервер с _target/out/starter-app_
2) Переместить директорию _jvms_ внутрь _starter-app_
3) Внутри директории _starter-app_ создать каталог _jre_default_ в который скопировать все jre по умолчанию они находятся в starter-app/example-compiled-app/jvms, вы можете использовать свои jre с такой же самой структурой

Пример того как должна выглядеть структура на сервере можно перейдя по [ссылке](https://github.com/gdevby/starter-app/tree/master/example-compiled-app/server). 
<br>

Приступить к загрузке и запуску нашего прилодения можно двумя способами:<br>
1)Установщик. Узнать как создать установщик под вашу ОС можно в разделе **Creating Installers**<br>
2)Starter-core. Для этого необходимо перейти в директорию starter-core и выполнить команду
```
java -jar target/starter-core-1.912.jar -uriAppConfig http://localhost:81/starter-app
```
_starter-app имя вашего приложения которое вы указали при генерации конфигов. По умолчанию установлено starter-app_
<br>






