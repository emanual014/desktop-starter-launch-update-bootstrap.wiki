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
java -jar target/config-generator-1.912.jar -name bootstrap
``` 
В данном примере через аргументы мы указали название приложения <i>bootstrap</i>. <br>
После чего в корне проекта появиться директория <i>jvms</i> которая хранит конфиг файлы jre. <br>
Внутри директории  <i>target/out</i> будет находиться каталог <i>bootstrap</i>.  <br>
Далее необходимо переместить директории  <i>jvms</i> и директорию <i>bootstrap</i> на сервер для дальнейшей загрузки, так же необходимо создать директорию <i>jre_default</i> поместить в эту директорию jre для загрузки и запуска приложения. Пример того как должна выглядеть структура на сервере можно перейдя по [ссылке](https://github.com/gdevby/starter-app/tree/master/example-compiled-app/server). Так же необходимо добавить в директорию <i>bootstrap</i>  скомпелированый jar файл для запуска приложения из директории <i>starter-core/target/starter-core-1.912.jar</i>








