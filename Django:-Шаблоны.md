Шаблоны (template) отвечают за формирование внешнего вида приложения. Шаблоны предоставляют специальный синтаксис, который позволяет внедрять данные в HTML.

**In a nutshell**

1. создать папку с templates

![](https://sun9-38.userapi.com/impg/PjCjSnBl9G6JIwIMs2fpnPqLgjbvGWjWhwzD0Q/ZujE4dCCY4A.jpg?size=203x562&quality=96&sign=08c7cb71ca7334f07018be7de26c4b6b&type=album)

2. указать путь к этой папке в settings.py

![](https://sun9-44.userapi.com/impg/wMbnzJhKsJtsdQq1G8-aEhP_3sQriSHR5xR7Ow/aoU5VjlJBRQ.jpg?size=537x380&quality=96&sign=c3fb47a4da60159e97716a15fe525ef3&type=album)

3. сделать **html** файл.

4. использовать функцию **render** или **TemplateRespone**

from django.shortcuts import render
 
```python
def index(request):
    return render(request, "index.html")
```


## TemplateRespone

Класс **TemplateResponse** делает то же самое, что и функция render 

```python
from django.template.response import TemplateResponse
  
def index(request):
    return TemplateResponse(request,  "firstapp/home.html")
```


# Передача данных в шаблоны

Супер важное преимущество шаблонов в том, что мы можем передать в них данные, которые генерируются динамически в представлениях. Причем есть много способов сделать это.

Для самых простых данных применяется простая пара фигурных скобок.

```
{{ название объекта }}
```

### Пример: нужно передать две переменные из представления

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Hello Django</title>
</head>
<body>
    <h2>{{ header }}</h2>
    <p>{{ message }}</p>
</body>
</html>
```

**функцию-обработчик надо переписать следующим образом**

```python
def index(request):
    data = {"header": "Hello Django", "message": "Welcome to Python"}
    return render(request, "index.html", context=data)
```

добавляется третий параметр в функцию render также называемый _контекстом_

в качесвте значения для _контекста_ передается словарь.

## Передача сложных данных

```html
<body>
    <h1>Hello from Home.html!</h1>
    <h3>{{header}}</h3>
    <h3>Name: {{user.name}} Age: {{user.age}}</h3>
    <h3>Street {{addres.0}}, house: {{addres.1}}, flat: {{addres.2}}</h3>
    <h3>Langs: {{langs.0}}, {{langs.1}}, {{langs.2}}, {{langs.3}}</h3>
</body>
```

```python
def index(request):
    # data = {'name': 'Robert', 'phone': 78981941}
    # третий параметр еще называется контекстом
    header = "Info about person"
    langs = ["English", "Dutch", "French", "Japanese"]
    user = {'name': 'Tom', 'age':18}
    addres = ("Сиреневая", 10, 3)

    data = {"header": header, "user": user, "langs": langs, "addres": addres}
    return render(request, 'firstapp/home.html', context=data)
```



![](https://sun9-31.userapi.com/impg/2TfMIrbp69CsBELLJ0WJ2BBGkIzukDAhJUkELw/JoBoIF5T4WE.jpg?size=715x415&quality=96&sign=2830a1989f0f0af1e4b6c12e6f547efb&type=album)


Того же самого можно добиться с помощью класса TemplateRespone:

```python
return TemplateResponse(request,  "index.html", data)
```


# Статический файлы

Веб-приложение почти всегда использует какие-то статические файлы.

**Статические файлы** - это те, которые сервер получает в неизмененном виде (например, картинки, файлы стилей css, скрипты js). **Динамические** это те, которые сервер обрабатывает (php/python)



html лежит в **template**

статические файлы лежат в **static** (css в подкаталоге css, картинки в images и тд). Подобным образом создаются каталоги и для других типов файлов.

![](https://sun9-60.userapi.com/impg/GgT6Gr6CAhrJKwHZW0-rw9ADNzjC14zUWZi2Qw/-ZmR3LbHXXA.jpg?size=216x181&quality=96&sign=87a149be4097e282d1656d287404c4af&type=album)


Чтобы использовать статические файлы в шаблоне нужно указать такую строку.

{% load static %}

Это указывается в самом начале после тэга DOCTYPE.


в конце settings.py нужно добавить

STATICFILES_DIRS = [
    os.path.join(BASE_DIR, 'static'),
]


```html
<!DOCTYPE html>
{% load static %}
<html>
<head>
    <meta charset="utf-8" />
    <link rel="stylesheet" href={% static "css/styles.css" %} />
    <title>Hello Django</title>
</head>
<body>
    <h1>Another image</h1>
    <img src={% static "images/eddy.jpeg"%} alt="Stones along the river" >
</body>
</html>
```

# TemplateView

Если в ответ на запрос нужно просто отправить html страницу для этого не обязательно использовать функцию-представлений.

Можно сразу пульнуть html код, обрабатывать же ничего не надо...

Чтобы это сделать просто меняем **urls.py** следующим образом


```python
from django.views.generic import TemplateView
from firstapp import views


urlpatterns = [
    path('', views.index, name='home'),     # третий параметр (дополнительный) определяет имя маршрута

    re_path(r'^about/', TemplateView.as_view(template_name='firstapp/about.html')),
    re_path(r'^contact/', TemplateView.as_view(template_name='firstapp/contact.html')),
    path('admin/', admin.site.urls),
]
```


## Передача параметров в шаблон с помощью **TemplateView**

для этого в функции **as_view** нужно использовать доп. параметр **extra_context**.

на вход он так же как и **context** в **render** принимает словарь.

```python
    re_path(r'^about/', TemplateView.as_view(template_name='firstapp/about.html', extra_context={'info': 'О ля ля'})),
```

Теперь html может использовать переданные параметры.
Это делается с помощью двойных фигурных скобок.

```html
    <h2>{{info}}</h2>
```


# Конфигурация шаблонов

За конфигурацию шаблонов в проекте отвечает переменная **TEMPLATES** в файле **setting.py**

```python
TEMPLATES = [
    {
        'BACKEND': 'django.template.backends.django.DjangoTemplates',
        'DIRS': [],
        'APP_DIRS': True,
        'OPTIONS': {
            'context_processors': [
                'django.template.context_processors.debug',
                'django.template.context_processors.request',
                'django.contrib.auth.context_processors.auth',
                'django.contrib.messages.context_processors.messages',
            ],
        },
    },
]
```

- Переменная **BACKEND** указывает, что надо использовать шаблоны Django

- Переменная **DIRS** указывает на каталоги в проекте, которые будут содержать шаблоны

- Переменная **APP_DIRS** при значении True указывает, что поиск шаблонов будет производиться не только в самой папке, указанной в параметре DIRS, но и в ее подкаталогах. Если такое поведение недопустимо, то можно установить значение False.

- Переменная **OPTIONS** указывает, какие обработчики (процессоры) будут использоваться при обработке шаблонов.


# Расширение шаблонов

Базовый шаблон (base.html) - это что-то вроде суперкласса. 
Что-то вроде наследования для html, нужно чтобы переопределенять разные html страницы на основе уже существующей. а когда что-то нужно поменять мы меняем одну и меняются все и сразу. 

**base.html**

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>{% block title %}Default title{% endblock title %}</title>
</head>
<body>
    <h1>{% block header %}{% endblock header %}</h1>
    <div>{% block content%}{% endblock content %}</div>
    <div>Footer</div>
</body>
</html>
```


возьмем блок titile. 

Когда другие шаблоны будут применять данный шаблон, то они могут определить для блока title какое-то свое содержимое.


Применяется базовый шаблон следующим образом:

```html
{% extends "base.html" %}
{% block title %}Index{% endblock title %}
{% block header %}Главная{% endblock header %}
```

Все просто и понятно.

Еще пример

```html
{% extends "base.html" %}
{% block title %}About{% endblock title %}
{% block header %}О сайте{% endblock header %}
 
{% block content %}
<p>Wilkommen!</p>
<p>Ni hao!</p>
{% endblock content %}
```

Таким образом, если нам потребуется изменить структуру всех веб-страниц сайта, добавить новые элементы или убрать старые, то достаточно будет изменить один базовый шаблон.

# Встроенные теги

Django предоставляет возможность использовать в шаблонах ряд специальных тегов, которые упрощают вывод некоторых данных. 


**Dates:**

Tag: {% now "format of data" %} позволяет вывести системное время.

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Hello Django</title>
</head>
<body>
    <p>{% now "Y" %}</p>
    <p>{% now "F j Y" %}</p>
    <p>{% now "N, j, Y" %}</p>
    <p>{% now "N j, Y, P" %}</p>
</body>
</html>
```




**if..else**

Tag {% if %} {% endif %} позволяет выводить в шаблоне определенное содержание в зависимости от некоторого условия. В качестве параметра тегу if передается выражение, которое должно возвращать True или False.


```python 
def index(request):
    data = {"n" : 5}
    return render(request, "index.html", context=data)
```


```html
{% if n > 0 %}
    <p>Число положительное</p>
{% endif %}
```

C помощью доп. тега {% else %} можно вывести контент в случае, если условие после if равно False:

```html
{% if n > 0 %}
    <p>Число положительное</p>
{% else %}
    <p>Число отрицательное или равно нулю</p>
{% endif %}
```


Также есть тег {% elif %}. И понятно зачем он был создан.

```html
{% if n > 0 %}
    <p>Число положительное</p>
{% elif n < 0 %}
    <p>Число отрицательное</p>
{% else %}
    <p>Число равно нулю</p>
{% endif %}
```

### Еще есть цикл **for**

Тег принимает в качестве параметра некоторую коллекцию и пробегается по этой коллекции, обрабатывая каждый ее элемент.

```html
{% for element in collection %}

{% endfor %}
```


[Подробнее ](https://metanit.com/python/django/2.7.php)













