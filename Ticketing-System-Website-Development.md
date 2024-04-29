[<-- Back to Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97)

This page covers the development of a basic ticketing system using Django. The guide I used for the basic setup of the web application and inspiration for the website code is found at the article [here](https://medium.com/@gingerkirsch/basic-web-app-with-django-1cd947d16240), and also on the github page linked [here](https://github.com/gingerkirsch/ticketApp). I have edited the code from its original form, but used the files found in the reference links as inspiration for this web application.

Before following the steps on this page, make sure that Django is installed by following the instructions [here](https://github.com/Zacham17/CNCS-Capstone/wiki/Django-Installation-and-Setup). 

The following steps were taken to set up the ticketing system on the Web Server. They outline commands used, and files created/edited to develop the website. Please note that the steps taken all took place on the Web Server running ubuntu.

❗ IMPORTANT: All steps outlined below are taken from within the python virtual environment that was set up in the previous stage. Make sure that you are operating from within the virtual environment:
```
cd ~/ticketingSystemSite
```
```
source my_env/bin/activate
```

***

**Step 1. Start a Django Project**
```
django-admin startproject ticketSite
```
<br>  

**Step 2. Change to the Project directory that was created**
```
cd ticketSite
```
❗ This will be the directory that is operated from for the remainder of these steps. All paths specified from this point on are relative to this directory
<br>  

**Step 3. Start an app called "ticketApp"** 
```
python3 manage.py startapp ticketApp
```
<br>  

**4. Edit the "INSTALLED_APPS" section of ticketSite/settings.py to contain an app called ticketApp**
```
nano ticketSite/settings.py
```
Edit the INSTALLED_APPS portion of the file to look like the following:\
![image](https://github.com/Zacham17/CNCS-Capstone/assets/70924115/1c2d9944-2d49-48bb-b87f-a83f32546a32)\
Save and Close the file.\
<br>  


**Step 5. Edit the ticketApp/models.py file to contain ticket statuses:**
```
nano ticketApp/models.py
```
Add the following code to the file:
```
class TicketStatus(models.TextChoices):
 TO_DO = 'To Do'
 IN_PROGRESS = 'In Progress'
 IN_REVIEW = 'In Review'
 DONE = 'Done'
```
Save and close the file\
<br>  

**Step 6. Configure tickets so that they can be assigned to a user and contain metadata such as creation dates and update dates**\
This step is done by adding the following code to the ticketApp/models.py.
```
nano ticketApp/models.py
```
Add the following line to the top of the file:
```
from django.contrib.auth.models import User
```
Add ticket definition information shown below to the file.
```
class Ticket(models.Model):
 title = models.CharField(max_length=100)
 assignee = models.ForeignKey(User, null=True, blank = True, on_delete=models.CASCADE)
 status = models.CharField(max_length=25, choices=TicketStatus.choices, default=TicketStatus.TO_DO)
 description = models.TextField()
 created_at = models.DateTimeField('created at', auto_now_add=True)
 updated_at = models.DateTimeField('updated at', auto_now=True)
```
Save and Close the file.\
<br>  

**7. Connect the ticketing system to the administrator. This is done by adding the following code to the ticketApp/admin.py file.**
```
nano ticketApp/admin.py
```
Add the following code to the file.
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
Save and close the file.\
<br>  

**Step 8. Apply the changes that have been made using the commands below:** 
```
python3 manage.py makemigrations
```
```
python3 manage.py migrate
```
<br>  

**Step 9. Create an administrative user for the ticketing system.**
```
python3 manage.py createsuperuser
```
After running the command, follow the prompts according to your needs.\
<br>  

**Step 10. Configure a public interface for the website.**\
Now that an administrative interface has been configured, a more public interface can be configured. To start create and edit the ticketApp/urls.py:
```
nano ticketApp/urls.py
```
Add the following code to the file:
```
from django.urls import path
from . import views
urlpatterns = [
    path('', views.index, name='index'),
    path('ticket/<int:ticket_id>', views.ticket_by_id, name='ticket_by_id')
]
```
Save and close the file.\
<br>  

**Step 11. The ticketSite/urls.py file also needs to be configured**
```
nano ticketSite/urls.py
```
Add the following code to the file
```
from django.contrib import admin
from django.urls import path, include
urlpatterns = [
    path('', include("ticketApp.urls")),
    path('admin/', admin.site.urls),
]
```
Save and close the file.\
<br>  

**Step 12. Views need to be defined in order for users to actually be able to navigate to the specified URLs.**
```
nano ticketApp/views.py
```
The following code needs to be added to the file.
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
Save and close the file.\
<br>  

**Step 13. Create a directory to store templates for the application to reference.**
```
mkdir ticketApp/templates
```

**Step 14. Create HTML files within the created ticketApp/templates directory.**\
There are three HTML files to be created within the ticketApp/templates directory. The files to be created are base.html, index.html, and ticket_by_id.html. The following three files and their contents are covered below.

### 📃**base.html**
The base.html file specifies aspects of the web application that will remain the same across all pages. This file is referenced by other files as a base to build off of. To create the base.html file, use the command below:
```
nano ticketApp/templates/base.html
```
Add the code that is found [linked here](https://github.com/Zacham17/CNCS-Capstone/blob/main/Final%20Files/ticketSite/ticketApp/templates/base.html) to the file.
> ❗ You will have to change some of the lines so pay attention to comments in the code:
You will have to update the iframe code in the sidebar section of the html code to reflect the iframes for your kibana dashboards. The snippet of code below is an example of what will need to be changed:
```
    <div id="page1" class="page-content">
      <!-- Page 1 Header -->
      <div class="page-header">
        <h2>Filebeat Syslog</h2>
      </div>
      <!-- Content for Page 1 -->
      <iframe src="ADD YOUR KIBANA IFRAME CODE HERE"></iframe> //ADD IFRAME TO THIS LINE
    </div>
```

To get the iFrame code for a kibana dashboard, On any dashboard in the web browser, click "Share" > "Embed Code". Then select "Saved Object" and click "Copy iFrame Code" to copy the iframe code to your clipboard. You can paste this code directly into the iframe tag in the html code.


### 📃**index.html**
The index.html file specifies the main page for the website, showing a list of all helpdesk tickets and providing links to access each ticket. To create the index.html file, use the command below:
```
nano ticketApp/templates/index.html
```
Add the code that is found [linked here](https://github.com/Zacham17/CNCS-Capstone/blob/main/Final%20Files/ticketSite/ticketApp/templates/index.html) to the file.\
<br>

### 📃**ticket_by_id.html**
The ticket_by_id.html file specifies the specific web pages that will be used to view each ticket and its content. To create the base.html file, use the command below:
```
nano ticketApp/templates/ticket_by_id.html
```
Add the code that is found [linked here](https://github.com/Zacham17/CNCS-Capstone/blob/main/Final%20Files/ticketSite/ticketApp/templates/ticket_by_id.html) to the file.\
<br>


**Step 15. Create the directory path ticketApp/static/css**\
We will be adding CSS to style the web pages. To do this, we must make more directories to add to the structure of the web application to store the CSS files. The commands below should be used to make these directories.
```
mkdir ticketApp/static
```
```
mkdir ticketApp/static/css
```

**Step 16. Create and edit the file testApp/static/css/style.css**\
A style.css file must be created to specify and apply styles to the webpages. Create the file by running the command below:
```
nano ticketApp/static/css/style.css
```
Add the code that can be found [here](https://github.com/Zacham17/CNCS-Capstone/blob/main/Final%20Files/ticketSite/ticketApp/static/css/style.css), to the file. This will add visual improvements to the website.\
<br>  

**Step 17. Add a file called output.txt to the main web application directory**
In the future of the project, there will be a file called output.txt that contains important contents for the web page to display. For now, we will create a simple version of this file for the web page to display until we complete future steps in the project. For now, we will just add basic text to the file. To do this use the command below:
```
echo "Testing output file" > output.txt
```

**Step 18. Start the web application**
The web application can be started using python and required an IP and port to be specified. Any open port can be used. I used port 8000 for this project. A command with the syntax below can be used:
```
python3 manage.py runserver [DJANGO_SERVER_IP]:[PORT]
```
💡 NOTE: The web application can be stopped using "Ctrl + C" at any time. It can be restarted using the same command specified above.

### End Notes
You have now officially finished developing the website portion of the Django Web Application. You can view the website by navigating to https://WEB_SERVER_IP:PORT. You should see the ticketing system appear in the browser. Now that the web application is configured, you can move onto the next main step of the project: "Python Elasticsearch Query and Data Parsing Implementation", on the [Project Replication Page](https://github.com/Zacham17/CNCS-Capstone/wiki/%F0%9F%94%97%E2%9C%8D%EF%B8%8FProject-Replication%E2%9C%8D%EF%B8%8F%F0%9F%94%97). 




