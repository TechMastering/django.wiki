<h1>Welcome to the django wiki!</h1>
How to install in distribution based on ubuntu, first needed pip and virtualenv preinstalled pip and virtualenv.<br>

link:https://www.digitalocean.com/community/tutorials/how-to-install-the-django-web-framework-on-ubuntu-14-04<br>


sudo apt-get install python2.7-dev python-pip;sudo pip install virtualenv

Paste in your terminal, step by step;<br>

Step 1 - "mkdir yourproject"<br>
step 2 - "cd yourproject"<br>
Step 3 - "virtualenv venv -p /usr/bin/python2.7"<br>
step 4 - "source venv/bin/activate"<br>
Step 5 - "pip install -U django==1.6"<br>
Step 6 - "django-admin startproject yourproject"<br>
Step 7 - "cd project"<br>
Step 8 - python manage.py migrate --run-syncdb<br>
Step 9 - "python manage.py runserver"<br>
Step 10 - use for exit "deactivate"<br>
