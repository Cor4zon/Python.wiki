# Создание моделей и миграции базы данных


**С помощью моделей осуществляется взаимодействие с БД**

Модели в Django описывают структуру используемых данных. Используемые в программе данные хранятся в БД, и с помощью моделей осуществляется взаимодействие с БД.

Для работы с БД в проекте django в файле settings.py определен параметр DATABASES:

```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': os.path.join(BASE_DIR, 'db.sqlite3'),
    }
}
```


**ENGINE** - движое для доступа к бд;

**NAME** - указывает на путь к бд.

Чтобы использовать другие СУБД, необходимо установить соответствующий пакет.

![](https://sun1-20.userapi.com/impg/MlK5OwWI4nvKeXOTtuBCDxep4PimWET6Lvivlg/o3wPEWsBl1c.jpg?size=353x199&quality=96&sign=a168c6d76de052b573f9079afda588a2&type=album)


## Создание моделей 

Нам нужен файл **models.py**

Он дефолту добавляется при создании проекта.

Любая модель это класс, унаследованный от **django.db.models.Model**

```python
from django.db import models
 
class Person(models.Model):
    name = models.CharField(max_length=20)
    age = models.IntegerField()
```

Каждая модель сопоставляется с определенной таблицей в базе данных. 

Создание и выполнение миграции (миграция преобразует бд в соответствие с определенной моделью):

![](https://sun9-80.userapi.com/impg/OQm-VLW8mDfputa0V7lc6mY9sIg0HfvKmF4BgA/Nq979UR5aNY.jpg?size=733x84&quality=96&sign=bc9aa9ec965e4d725d951ea619f319e1&type=album)


## важная команда

**python manage.py makemigrations**


внезапно пакет migrations обновился

```python
from django.db import migrations, models


class Migration(migrations.Migration):

    initial = True

    dependencies = [
    ]

    operations = [
        migrations.CreateModel(
            name='Person',
            fields=[
                ('id', models.BigAutoField(auto_created=True, primary_key=True, serialize=False, verbose_name='ID')),
                ('name', models.CharField(max_length=20)),
                ('age', models.IntegerField()),
            ],
        ),
    ]
```


интересный факт: первичный ключ создался по умолчанию.


выполнение миграции с помощью команды:

**python manage.py migrate**

создаст реальную таблицу. ее потом можно посмотреть в специальной проге для конкретной бд. pgadmin?

[типы полей моделей и сопоставление с реальными субд](https://metanit.com/python/django/5.2.php)





















