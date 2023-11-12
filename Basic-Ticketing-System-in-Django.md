[<-- Back to Design Project 2 Landing Page](https://github.com/Zacham17/CNCS-Capstone/wiki/Design-Project-2-Complete)<br>
<br>

This page covers the development of a basic ticketing system using Django. The guide used to create this documentation can be found [here](https://medium.com/@gingerkirsch/basic-web-app-with-django-1cd947d16240).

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

10. Run the server using ```python3 manage.py runserver```. This runs the application on localhost port 8000 only. To run the application on another interface, you can specify using the following syntax: ```python3 manage.py runserver [DJANGO_HOST_IP]:[HOST_PORT]```

