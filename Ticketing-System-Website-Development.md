[<-- Back to Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97)

This page covers the development of a basic ticketing system using Django. The guide I used for the basic setup of the web application and inspiration for the website code is found [here](https://medium.com/@gingerkirsch/basic-web-app-with-django-1cd947d16240).

Before following the steps on this page, follow the instructions [here](https://github.com/Zacham17/CNCS-Capstone/wiki/Django-Installation). The following steps take place from within the virtual environment that was activated before django installation.

1. Start a Django Project
```django-admin startproject ticketSite```

2. Change to the Project directory that was created
```cd ticketSite```
This will be the directory that is operated from for the remainder of these steps. All paths specified from this point on are relative to this directory

3. Start an app called "ticketApp"
```Python3 manage.py startapp ticketApp```

4. Edit the "INSTALLED_APPS" section of ticketSite/settings.py to contain an app called ticketApp.
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/1c2d9944-2d49-48bb-b87f-a83f32546a32)

5. Edit the ticketApp/models.py file to contain ticket statuses. This is done in the ticketApp/models.py file. Add the following code to the file:
```
class TicketStatus(models.TextChoices):
 TO_DO = 'To Do'
 IN_PROGRESS = 'In Progress'
 IN_REVIEW = 'In Review'
 DONE = 'Done'
```

6. Configure tickets so that they can be assigned to a user and contain metadata such as creation dates and update dates. This is done by adding the following code to the ticketApp/models.py
```
class Ticket(models.Model):
 title = models.CharField(max_length=100)
 assignee = models.ForeignKey(User, null=True, blank = True, on_delete=models.CASCADE)
 status = models.CharField(max_length=25, choices=TicketStatus.choices, default=TicketStatus.TO_DO)
 description = models.TextField()
 created_at = models.DateTimeField('created at', auto_now_add=True)
 updated_at = models.DateTimeField('updated at', auto_now=True)
```

7. Connect the ticketing system to the administrator. This is done by adding the following code to the ticketApp/admin.py file.
```
from django.contrib import admin
from .models import Ticket
class TicketAdmin(admin.ModelAdmin):
  date_hierarchy = 'created_at'
  list_filter = ('status', 'assignee')
  list_display = ('id', 'title', 'status', 'assignee', 'description', 'updated_at')
  search_fields = ['title','status']
admin.site.register(Ticket, TicketAdmin)
```

8. Apply the changes that have been made using the commands below:
```
python3 manage.py makemigrations

python3 manage.py migrate
```

9. Create an administrative user for the ticketing system.
```python3 manage.py createsuperuser```

10. Now that an administrative interface has been configured, a more public interface can be configured. To start edit the ticketApp/urls.py file by adding the following code:
```
from django.urls import path
from . import views
urlpatterns = [
    path('', views.index, name='index'),
    path('ticket/<int:ticket_id>', views.ticket_by_id, name='ticket_by_id')
]
```

11. The ticketSite/urls.py file also needs to be configured. Add the following code to the file:
```
from django.contrib import admin
from django.urls import path, include
urlpatterns = [
    path('', include("ticketApp.urls")),
    path('admin/', admin.site.urls),
]
```

12. Views need to be defined in order for users to actually be able to navigate to the specified URLs. The following code needs to be added to ticketApp/views.py
```
from django.shortcuts import render
from .models import Ticket
from django.http import HttpResponse

def index(request):
 tickets = Ticket.objects.order_by('-created_at')[:5]
 return render(request,'index.html', {'tickets': tickets})
def ticket_by_id(request, ticket_id):
 ticket = Ticket.objects.get(pk=ticket_id)
 return render(request, 'ticket_by_id.html', {'ticket':ticket})
```

13. Create a directory to store templates for the application to reference.
```mkdir ticketApp/templates```

14. Create html files within the created ticketApp/templates directory. The template names and associated code are as follows:<br>

**base.html**
```
<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>{% block title %}Tickets{% endblock %}</title>
  {% load static %}
  <link rel="stylesheet" type="text/css" href="{% static 'css/style.css' %}">
</head>
<body>
  <div class="header">
    <a class="logo">Ticketing System</a>
    <div class="header-right">
      <a href="{% url 'index' %}"" class=sel>Tickets</a>
      <a href="/admin/" class=sel>Admin Site</a>
    </div>
  </div>
   <div id="body">
   {% block content %}{% endblock %}
  </div>
</body>
</html>
```
<br>

**index.html**

```
{% extends 'base.html' %}
{% block title %} Tickets {% endblock %}
{% block content %}
<table class="styled-table">
 <thead>
  <tr>
   <th>Ticket</th>
   <th>Summary</th>
   <th>Status</th>
   <th>Assignee</th>
   <th>Created</th>
   <th>Last Updated</th>
  </tr>
 </thead>
 <tbody>
  {% for ticket in tickets %}
  <tr>
   <td><a href="/ticket/{{ticket.id}}">{{ticket.id}}</td>
   <td>{{ticket.title}}</td>
   <td>{{ticket.status}}</td>
   <td>{{ticket.assignee}}</td>
   <td>{{ticket.created_at}}</td>
   <td>{{ticket.updated_at}}</td>
  </tr>
  {% endfor %}
 </tbody>
</table>
{% endblock %}
```
<br>

**ticket_by_id.html**

```
{% extends 'base.html' %}
{% block title %} Ticket #{{ticket.id}} {% endblock %}
{% block content %}
<div class="ticket">
 <table class="styled-table">
 <h2> Ticket #{{ticket.id}}</h2>
 <tbody>
  <tr>
   <td>Title</td>
   <td>{{ticket.title}}</td>
  </tr>
  <tr>
   <td>Status</td>
   <td>{{ticket.status}}</td>
  </tr>
  <tr>
   <td>Assignee</td>
   <td>{{ticket.assignee}}</td>
  </tr>
  <tr>
   <td>Description</td>
   <td>{{ticket.description}}</td>
  </tr>
  <tr>
   <td>Created At</td>
   <td>{{ticket.created_at}}</td>
  </tr>
  <tr>
   <td>Updated At</td>
   <td>{{ticket.updated_at}}</td>
  </tr>
 </tbody>
 </table>
</div>
{% endblock %}
```
15. Run the server using ```python3 manage.py runserver```. This runs the application on localhost port 8000 only. To run the application on another interface, you can specify using the following syntax: ```python3 manage.py runserver [DJANGO_HOST_IP]:[HOST_PORT]```

The server looks really bare bones at this point. The UI can be made nicer using a CSS file.

16. Stop the running application using Ctrl-C

17. Create the directory path testApp/static/css:
```mkdir testApp/static``` and ```mkdir testApp/static/css```

18. Create the file testApp/static/css/style.css, and add the code that can be found [here](https://github.com/gingerkirsch/ticketApp/blob/main/ticketApp/static/style.css), to the file.

19. Start the appliction again using ```python3 manage.py runserver [DJANGO_HOST_IP]:[HOST_PORT]```.

Now the ticketing system is user friendly and has a much better looking interface.

