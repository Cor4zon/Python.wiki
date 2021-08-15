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
