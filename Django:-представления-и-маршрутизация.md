Центральным моментов любого веб-приложения является обработка запроса, который отправляет пользователь.

В Джанго за обработку запроса отвечают представления aka views aka вьюхи;

По простому говоря представления определяют функции обработки, которые принимают данные запроса в виде объекта request  и генерируют некоторый результат, который потом отправляют пользователю.


## (obviously) Результат можно генерировать разными способами

Например, с помощью класса HttpResponse (он возвращает в ответ строку).


# Определение маршрутов и функции path и re_path

у функции path есть недостаток. если мы опечатаемся и, например, поставим слеш в конце url'a - **все сломается**

![](https://sun9-76.userapi.com/impg/r2T7dokvCy3m9cxU6FHAVZbQycN93LS9du0Rcg/qhxl388c8A0.jpg?size=718x296&quality=96&sign=acf61501250bd3506785daa1bbffb0e9&type=album)


функция re_path помогает избежать этого. эта функция поддерживает работу с регулярными выражениями.


## Очередность маршрутов 

Система проверяет соответствие запроса маршруту поочередно начиная с первого и до последнего (сверху вниз). Поэтому более общие маршруты должны находится внизу.

Пример:

```python
from django.urls import path
from django.urls import re_path
from firstapp import views
 
urlpatterns = [
    re_path(r'^about/contact/', views.contact),
    re_path(r'^about', views.about),
    path('', views.index),
]
```


# Параметры представлений 

```python
from django.http import HttpResponse
 
def products(request, productid):
    output = "<h2>Product № {0}</h2>".format(productid)
    return HttpResponse(output)
 
def users(request, id, name):
    output = "<h2>User</h2><h3>id: {0}  name: {1}</h3>".format(id, name)
    return HttpResponse(output)
```


Тут самое вкусное это регулярные выражения

```python
from django.urls import re_path
from firstapp import views
 
urlpatterns = [
    re_path(r'^products/(?P<productid>\d+)/', views.products),
    re_path(r'^users/(?P<id>\d+)/(?P<name>\D+)/', views.users),
]
```


Общее выражение для представления параметра:

?P<>

или ?P<>регулярное_выражение

?P<id>\d+ означает, что id - это последовательность цифр

?P<name>\D+ означает, что name - это последовательность букв.

Количество параметров и их названия в шаблонах адресов URL должно соответствовать количеству и названиям параметров соответствующих им функций обработчиков. 


-------

Мы можем случайно передать параметр значение которого не соответствует значению регулярного выражений или мы можем вообще не передать параметра. В этом случае все сломается, чтобы такого не было нужно

1. определить значение параметра в функции по дефолту

2. добавить дополнительный маршрут в urls.py с помощью функции path/re_path

**PROFIT!**


## То же самое с функцие **path**


```python
urlpatterns = [
    path('products/<int:productid>/', views.products),
    path('users/<int:id>/<name>/', views.users),
]
```


# Параметры через адрес URL **VS** параметры строки запроса

Параметры через URL: http://localhost/index/3/Tom/

Параметры строки запроса: http://localhost/index?id=3&name=Tom 

Параметры строки запроса указываются после вопросительного знака. Идут парами, как в словаре ключ=значение


Для получения параметров из строки запроса используется метод **request.GET.get()**

example:

```python
def about(request, category="cat"):
    # первый параметр, название ключа который нужно извлечь из строки запроса
    # второй параметр - значение по умолчанию
    productid = request.GET.get("productid", 15)
    output = "Info about product {0} in category {1}".format(productid, category)
    return HttpResponse(output)


def contacts(request):
    name = request.GET.get("name", "Boris")
    phone = request.GET.get("phone", 234543543)
    return HttpResponse("This is contact name:{0}, phone:{1}".format(name, phone))
```


#Переадресация

Когда документ перемещают с одного адреса на другой мы можем воспользоваться механизмом переадресации, чтобы указать пользователям и поисковику, что документ теперь доступен на новом адресе.

Переадресация бывает **временная** и **постоянная**

Для создания временной переадресации применяют класс **HttpResponeRedirect** 

для создания постоянной переадресации применяют класс 
**HttpResponePermanentRedirect**

Пример,

```python
def index(request):
    return HttpResponse('Hello new brave world!')


def about(request, category="cat"):
    # первый параметр, название ключа который нужно извлечь из строки запроса
    # второй параметр - значение по умолчанию
    # productid = request.GET.get("productid", 15)
    # output = "Info about product {0} in category {1}".format(productid, category)
    # return HttpResponse(output)
    return HttpResponseRedirect("/index")

def contacts(request):
    name = request.GET.get("name", "Boris")
    phone = request.GET.get("phone", 234543543)
    return HttpResponse("This is contact name:{0}, phone:{1}".format(name, phone))


def new(request):
    return HttpResponsePermanentRedirect("/contacts")
```


# Статусные коды - это круто

![](https://sun9-70.userapi.com/impg/ofonVjj5BYaatkWQt_NSp257BZxNXc9ZZ74pIg/ATCo-c1mF_8.jpg?size=455x502&quality=96&sign=7e002b5b963e8d96f2708916fd27b1fd&type=album)


```python
from django.http import *
 
def m304(request):
    return HttpResponseNotModified()
 
def m400(request):
    return HttpResponseBadRequest("<h2>Bad Request</h2>")
 
def m403(request):
    return HttpResponseForbidden("<h2>Forbidden</h2>")
 
def m404(request):
    return HttpResponseNotFound("<h2>Not Found</h2>")
 
def m405(request):
    return HttpResponseNotAllowed("<h2>Method is not allowed</h2>")
 
def m410(request):
    return HttpResponseGone("<h2>Content is no longer here</h2>")
 
def m500(request):
    return HttpResponseServerError("<h2>Something is wrong</h2>")
```