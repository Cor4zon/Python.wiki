# Определение форм

Формы это "формы" для заполнения.


Обычно формы помещаются в forms.py

Каждая форма определяется в виде отдельного класса, расширяющего класс **forms.Form**


**forms.py**

```python
from django import forms
 
class UserForm(forms.Form):
    name = forms.CharField()
    age = forms.IntegerField()
```

**геолокация**

![](https://sun9-68.userapi.com/impg/Kc8GF-MBifaEJpaIzRAdVK1ofLAG0A6I0JeP1A/OIKazvMdfco.jpg?size=179x444&quality=96&sign=6c3252d7ffb9f5bb7d2650d000872b5e&type=album)

**views.py**

```python
from django.shortcuts import render
from .forms import UserForm
 
def index(request):
    userform = UserForm()
    return render(request, "index.html", {"form": userform})
```


**index.html**

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8" />
    <title>Django Forms</title>
</head>
<body>
    <table>
        {{ form }}
    </table>
</body>
</html>
```


**это вставиться в html на место переменной**

```html
<tr><th><label for="id_name">Name:</label></th><td><input type="text" name="name" required id="id_name" /></td></tr>
<tr><th><label for="id_age">Age:</label></th><td><input type="number" name="age" required id="id_age" /></td></tr>
```













