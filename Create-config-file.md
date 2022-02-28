В данном разделе будет описаны шаги, которые помогут создать конфиг файлы для запуска вашего приложения.<br>
Для тестов используем http://localhost:81/, который настроен на nginx, так как необходимы запросы типа HTTP get, HTTP head, а так же пускатель имеет докачку файлов.<br>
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
Данный модуль поддерживает ряд аргументов с помощью которых можно настроить приложения под себя, с полным списком аргументов можно ознакомиться [README.md](https://github.com/gdevby/desktop-starter-launch-update-bootstrap/blob/master/config-generator/README.md) и [README_RU](https://github.com/gdevby/desktop-starter-launch-update-bootstrap/blob/master/config-generator/README_RU.md).
После чего запустим исполняемый jar файл при помощи команды
```
java -jar target/config-generator-1.912.jar -url http://localhost:81/
``` 
В данном примере мы указали, что наши конфиги будут доступны по адресу _http://localhost:81/_. <br>
Каждая версия приложения имеет свой конфиг, например starter-app/1.0/appConfig.json.<br>
Когда пускатель запускается он берет последнюю версию конфига starter-app/appConfig.json на сервере.<br>

После чего появятся две директории:
1) _jres_configuration_default_ в корне проекта _config-generator_, которая хранит конфиги сгенирированных jre. <br>
2) _target/out/starter-app_ (или другим именем которое вы укажите), содержит файлы конфигурации вашего дэсктоп приложения.<br>

Теперь нам необходимо загрузить файлы конфигурации на сервер, для этого необходимо:
1) Скопировать директорию _starter-app_ на сервер с _target/out/starter-app_
2) Скопировать директорию _jres_configuration_default_ в _starter-app_
3) Скопировать директорию _jres_default_ в _starter-app_ c _starter-app/example-compiled-app/jres_default_

Пример того как должна выглядеть структура на сервере можно перейдя по [ссылке](https://github.com/gdevby/starter-app/tree/master/example-compiled-app/server). 
<br>

Приступить к загрузке и запуску нашего тестового дэсктоп приложения можно двумя способами:<br>
1)Установщик. Узнать как создать установщик под вашу ОС можно в разделе [**Creating Installers**](https://github.com/emanual014/desktop-starter-launch-update-bootstrap/wiki/Creating-Installers)<br>
2)Starter-core. Для этого необходимо перейти в директорию starter-core и выполнить команду
```
java -jar target/starter-core-1.912.jar -uriAppConfig http://locahost:81/starter-app/
```
_starter-app имя вашего приложения которое вы указали при генерации конфигов. По умолчанию установлено starter-app_
<br>

Аргумент -uriAppConfig лучше не использовать в релизе, только для тестов. Для основного приложения необходимо изменить в модуле starter-core значение в классе by.gdev.model.StarterAppConfig#DEFAULT_CONFIG на ваш URI и скомпилировать этот модуль.




