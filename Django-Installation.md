[<-- Back to Design Project 2 Landing Page](https://github.com/Zacham17/CNCS-Capstone/wiki/Design-Project-2-Complete)<br>
<br>

Django is a web application framework that can be used to develop and host web applications. In this project it will be used to develop and host the ticketing system web interface. It also comes with SQLite built in. The following steps explain how to install Django on an Ubuntu Server.

1. Update Packages
```sudo apt update```

2. Check Python Version
```python3 -V```

3. Install pip and venv for the appropriate python version(the example is for python 3). 
```sudo apt install python3-pip python3-venv```

4. Create Virtual Environment Location
```
mkdir ~/newproject
cd ~/newproject
```

5. Create the virtual environment
```python3 -m venv my_env```

6. Activate the environment
```source my_env/bin/activate```

7. Install Django from within the active virtual environment
```pip install django```

Django should now be successfully installed in the system. A guide for developing a basic ticketing system using Django can be found [here](https://github.com/Zacham17/CNCS-Capstone/wiki/Basic-Ticketing-System-in-Django).
