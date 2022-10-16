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

