PythonAnywhere is a web hosting service that will create web app instead of using the Django dev server with `manage.py runserver` and viewing your site on localhost.

The step involved:
1. Upload your code to PythonAnywhere
2. Set up virtualenv and other requirement
3. Set up your web app using the manual config option
4. Add any other setup (static files, environment variables etc)

-------------
### 1. Upload your code to PythonAnywhere ###

Use bash console in PythonAnywhere and clone your project.

`git clone https://github.com/myusername/myproject.git`

-------------

### 2. Set up virtualenv and other requirement ###
Again, in bash console, create and name the virtualenv after your project including select python version.

`$ mkvirtualenv --python=/usr/bin/python3.10 mysite-virtualenv`

`(mysite-virtualenv)$ pip install -r requirements.txt`

-------------
### 3. Set up your web app using the manual config option ###
Before you get to this stage, I suggest you know:
1. your Django project's path
2. name of the folder that contain setting.py
3. name of your virtualenv

* After you have all the information above, got to Web tab and choose add a new web app. Then, choose the "Manual Configuration" option and the version of Python that you used on your virtualenv. 
* Once finished, enter your virtualenv name.
* (optional) Enter the path to your project folder in the Code section on the web tab, eg /home/myusername/mysite in Source code and Working directory for a convenient hyperlink.

**Edit WSGI file**

This WSGI file is a different one from your Django project. The one you need to set up is inside the Code tab, look like this: `/var/www/yourusername_pythonanywhere_com_wsgi.py` or `/var/www/www_yourdomain_com_wsgi.py`. Click on it and it will take you to the editor page where you can modify it. 
In the file, you should comment everything out except the Django section or delete everything and use the following code:
```
# +++++++++++ DJANGO +++++++++++
# To use your own Django app use code like this:
import os
import sys

# assuming your Django settings file is at '/home/myusername/mysite/mysite/settings.py'
path = '/home/myusername/mysite'
if path not in sys.path:
    sys.path.insert(0, path)

os.environ['DJANGO_SETTINGS_MODULE'] = 'mysite.settings'

## Uncomment the lines below depending on your Django version
###### then, for Django >=1.5:
from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
###### or, for older Django <=1.4
#import django.core.handlers.wsgi
#application = django.core.handlers.wsgi.WSGIHandler()
```

Save the file, then hit the Reload button for your domain.

-------------------
### Database set up ###

Using bash console, cd to your project directory where `manage.py` is, and then run:
`./manage.py migrate`

-------------------
After do all the things that constructed above, it will not work yet. You will have to go to your `setting.py`, access through File tab, in `ALLOWED_HOST=[]`, you will have to either add `*` which means you allowed your project to be hosted by anywhere or you can add just the url you want.

Everything should work smoothly after this.
-------------------

## Work with static files
In settings.py,
```
STATIC_ROOT = os.path.join(BASE_DIR, "static")
```
Run this when deploying.
```
python manage.py collectstatic
```

-------------------
Reference:

https://help.pythonanywhere.com/pages/DeployExistingDjangoProject/

https://www.youtube.com/watch?v=1oOr7o3Cx1Y

https://help.pythonanywhere.com/pages/DjangoStaticFiles/

https://help.pythonanywhere.com/pages/DjangoStaticFiles/

