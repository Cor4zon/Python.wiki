проект на Django состоит из следующих элементов

![](https://sun9-34.userapi.com/impg/DpkCmMvyDaLu1TvcDYo9klC6sSOwioh8U37o-g/XtVRQg6VEQs.jpg?size=181x164&quality=96&sign=46debb11d31f71ac3f25a7a6b63abc33&type=album)

**manage.py ** - выполняет различные команды проекта, например, запускает приложение

helloProject:

**__init__.py** - данный файл указывает, что папка, в которой он хранится, является модулем. 

**settings.py** - содержит настройки конфигурации проекта.




**urls.py** - содержит шаблоны URL-адресов, по сути определяем систему маршрутизации проекта

**wsgi.py** - содержит свойства конфигурации WSGI (Web Server Gateway Inerface). Он используется при развертывании проекта.


Проект запускается на выполнение командой 

`python manage.py runserver`


результат:

![](https://sun9-29.userapi.com/impg/vOLwWRfzVKxvD4Anwkh77Ai0z-SdFGoculhzMQ/KUyutZQfo_M.jpg?size=807x137&quality=96&sign=d2dbd36d7803b028032ae8d4f4a10707&type=album)

![](https://sun9-16.userapi.com/impg/UtFIqEa1y9ROVS9czBJsZQ2iUno3RUOKO5U3XA/1AvhzKYdW_0.jpg?size=708x517&quality=96&sign=c986f6df0a23a307d3c9da28e00cc763&type=album)


## Создание первого приложения

Веб-приложение на Django состоит из нескольких отдельных приложений. Вместе они образуют полноценное веб-приложение.

Для создания своих веб-приложений мы можем воспользоваться командой:

`python manage.py starapp appName #any`

Список всех приложений можно посмотреть в проекте django в файлу settings.py;

когда мы создаем новое приложение его нужно туда добавить.

выглядит так:

![](https://sun9-2.userapi.com/impg/nB3Dd7eFbifBzkl_RAlFseFY-OB2onlXQHBXFw/2zSCHVlPGpk.jpg?size=678x194&quality=96&sign=f935433877a2b6fc984f8a0578a1a785&type=album)


# Рассмотрим структуру созданного приложения firstapp

-[](https://sun9-48.userapi.com/impg/Kl2KBizYbGRKRkyAu6GsJGitO8saH2W5lEijjQ/enp82-UYs_Q.jpg?size=160x167&quality=96&sign=0924e88b5e3168db0a0e6ee1df2eac2c&type=album)

- папка **migrations** хранит инфу, которая позволяет сопоставлять БД и определение моделей

- __init__.py : указывает интерпретатору python, что каталог будет рассматриватьс в качестве пакета. (пакеты нужны, чтобы придать проекту структуру)

- **admin.py** - предназначен для административных функций, в частности, здесь производится регистрация моделей, которые используются в интерфейсе администратора;

- **models.py** - определяет конфигурацию приложения

- **tests.py** - хранит тесты приложения

- **views.py** - определяет функции, которые получают запросы пользователей, обрабатывают их и возвращают ответ.

новые приложения нужно не забывать вносить в **settings.py**



