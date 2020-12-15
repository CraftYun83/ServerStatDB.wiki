# Building a Website with the Information using Python

-------------------------------------------------

### ***INFO:* This page is for intermediate Python developers, trying to do this course as a beginner will end up with you copying all the code (which is obviously not very good for learners).**

In this tutorial, I am going to be showing you how you can use the information from the YAML file to create your own statistic site for your Minecraft server!

-------------------------------------------------

### Requirements:

 - Python - https://www.python.org/downloads/ | 
Python is an interpreted, high-level and general-purpose programming language.


 - Django (pip package) - `pip install django` | 
Django is a backend Python library that allows users to easily create their own website.


 - PyYAML (pip package) - `pip install pyyaml` | 
PyYAML is a Python library which allows users to extract information from YAML files.

-------------------------------------------------

### Setting up the project:

You can create a new Django project by executing the following command in a command prompt : 

`django-admin startproject StatsWebsite`

StatsWebsite is the name of the Django project, you can set it to whatever you want.

Doing this command should create a folder in the directory you opened the command prompt in, so go into the folder and start another command prompt, you can close the other one now.

In this cmd, type in the following command:

`django-admin startapp statistics`

This command will start a new application, an application could be a webpage or an API, and will also create another folder **inside**  the project folder.

Now, inside the folder, create a file and name it `urls.py`

Also, create a folder inside the app's folder and call it `templates`

and then go inside that folder and make another folder called `statistics`, the name of this folder depends on the name of the app (My app is called statistics, so I called it statistics), doing this will help distinguish between the templates of this app and other apps you might make in the future.

**And that's setting up the project done!**

-------------------------------------------------


