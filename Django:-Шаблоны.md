Шаблоны (template) отвечают за формирование внешнего вида приложения. Шаблоны предоставляют специальный синтаксис, который позволяет внедрять данные в HTML.





## TemplateRespone

Класс TemplateResponse делает то же самое, что и функция render 

'''python
from django.template.response import TemplateResponse
  
def index(request):
    return TemplateResponse(request,  "firstapp/home.html")
'''