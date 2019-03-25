## Server Framework
The SPARC Data Portal is build on the Flask web development framework. Component leveraged in this project include:

1) [Flask](http://flask.pocoo.org/): A python based framework. Flask leverages [Jinja 2](http://jinja.pocoo.org/docs/2.10/) as its templating language.
2) [Flask Blueprints](http://flask.pocoo.org/docs/1.0/blueprints/): Support for modularizing the application. Using blueprints, we allow for different development teams to leverage the front-end tools that they prefer and increase the modularity of the SPARC Data Portal. 
3) [Flask-Marshmallow](https://flask-marshmallow.readthedocs.io/en/latest/): An object serialization/deserialization library

## Front-end Framework
The SPARC Portal technology stack has been configured to allow multiple front-end frameworks to be used side-by-side within the web-application. 

Using [Flask Blueprints](http://flask.pocoo.org/docs/1.0/blueprints/), modules are defined within the web-application. Each blueprint is registered in [app.py](https://github.com/nih-sparc/data-portal/blob/master/app.py) in the root folder of the application and should have its own folder within the project hierarchy. Each blueprint folder should have an html file that will be rendered and a Python file (```views.py```) configuring the Flask blueprint. A simple module can have the following hierarchy:

```
/module_name/
|-- __init__.py
|-- views.py
|-- static
|-- templates
    |-- <module_name>.html
```

The ```__init__.py``` file can be empty but is required by Flask. The ```<module_name>.html``` file should be formatted as a JinJa 2.0 template and extend the [base.html](https://github.com/nih-sparc/data-portal/blob/master/templates/base.html) template. This results in a unified header across all modules within the application. Please refer to the [Jinja 2](http://jinja.pocoo.org/docs/2.10/) documentation for details. A basic template for the HTML entry file is outlined below. Note that the application supports injection of content in both Header and Body of the HTML file and a Javascript section.

```
{% extends "base.html" %}
{% block header %}
  <!-- Place additional Header content here -->
{% endblock %}
{% block app %}
  <!-- Place body of HTML here -->
{% endblock %}
{% block javascript %}
  <!-- Place additional Javascript here -->
  <script type="text/javascript" src="_build/bundle.js"></script>
{% endblock %}
```
In order to support [Vue.js](https://vuejs.org/) modules, a custom Flask configuration is used which replaces the default Jinja markup for variables ```{{ }}``` to ```%% %%```. This configuration change can be found in [app.py](https://github.com/nih-sparc/data-portal/blob/master/app.py).

## Environment variables
The following environment variables are available in production through the ```Config``` class (see [here](https://github.com/nih-sparc/data-portal/blob/master/config.py)):

```
BLACKFYNN_API_TOKEN
BLACKFYNN_API_SECRET
BLACKFYNN_API_HOST
BLACKFYNN_CONCEPTS_API_HOST
```

## Deployment

The web application is deployed on [Heroku.com](https://heroku.com/) and is set up to automatically build from the Master branch in the GitHub repository. Heroku will automatically install requirements from the ```requirements.txt``` file in the root directory and will install dependencies in the ```package.json``` file. A post-build process is used to install and build any of the additional modules defined in the web-application. This is defined in the ```heroku-postbuild``` script in ```package.json```.

## Heroku
As mentioned above, Data Portal web application is deployed on Heroku, the app is built on an Ubuntu 18.04 image curated and maintained by Heroku called [Stacks](https://devcenter.heroku.com/articles/stack). By default, newly created Python apps are built with python3.6.8, more information can be found [here](https://devcenter.heroku.com/articles/python-support#specifying-a-python-version).


## Modules
The project consist of a number of independent modules. Each module is further described below:

* [Dashboard](https://github.com/nih-sparc/data-portal/wiki/Dashboard-(Module))
* [Browse](https://github.com/nih-sparc/data-portal/wiki/Browse-(Module))
* SPARC-SIM
* SPARC-MAP



