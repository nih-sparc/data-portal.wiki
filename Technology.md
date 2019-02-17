## Server Framework
The SPARC Data Portal is build on the Flask web development framework. Component leveraged in this project include:

1) [Flask](http://flask.pocoo.org/): A python based framework. Flask leverages [Jinja 2](http://jinja.pocoo.org/docs/2.10/) as its templating language.
2) [Flask Blueprints](http://flask.pocoo.org/docs/1.0/blueprints/): Support for modularizing the application
3) [Flask-Marshmallow](https://flask-marshmallow.readthedocs.io/en/latest/): An object serialization/deserialization library

## Front-end Framework
Intentionally, no specific front-end library has been defined as various cores/groups within the SPARC community indicated their own preferences. We leverage the Jinja templates to render a common header allow each module in the platform to be independently developed (potentially with its own frontend framework).

### Dashboard && Browse
The Dashboard is implemented as a [Vue.js](https://vuejs.org/) application. It leverages:

1) The module leverages [Single File Components](https://vuejs.org/v2/guide/single-file-components.html)
2) [Webpack](https://webpack.js.org/) is used to generate the distribution assets during/prior to deployment




