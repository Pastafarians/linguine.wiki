# Deploying Linguine

Linguine **should** work on all Unix/Linux environments, but production environments have only been tested on Linux environments. The Python wrapper for Stanford CoreNLP is not compatible with Windows environments, which prevents operations that require CoreNLP from completing if deployed on Windows systems..

## Dependencies

* Nodejs
* Npm
* Python 3.4
* MongoDB
* [NLTK Punkt model]
* Stanford Corenlp 3.6
* [Java 8 JRE](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html)

## Installing Linguine-Node

Refer to the documentation provided by the [linguine-node] (https://github.com/Pastafarians/linguine-node) project under the pastafarians organization. 

## Installing Linguine-Python

Same as the node client, make sure to refer to the [linguine-python documentation](https://github.com/Pastafarians/linguine-node) for installation instructions. 

## Installing MongoDB

A MongoDB client must be running on the default port for the linguine-node service to successfully start up. Please refer to the most up to date documentation on installing and running a [MongoDB instance for your distribution.](https://docs.mongodb.org/manual/installation/)

## Install Stanford CoreNLP Pywrapper

Stanford CoreNLP Pywrapper is a project that encapsulates Stanford CoreNLP's API and interfaces with it using a Python client, calling directly to the Java API functions. Java 8 is required for full functionality. 

1. Clone the repository [here.](https://github.com/Pastafarians/stanford_corenlp_pywrapper)
2. cd into the cloned project directory
3. execute `pip install --upgrade .` This will install the pip package in the current working directory, `.`

## Making Changes to Stanford CoreNLP Pywrapper

In order to rebuild the Java source, there is a helpful `build.sh` script included at the root of the pywrapper project. Once this is executed a new jarfile will be built that is included when `pip install` is executed on the user's machine. 

1. cd into the cloned project directory that contains your changes
2. run the `build.sh` script (Java 8 JDK required!)
3. execute `pip install --upgrade .`

In order to go through the entire analysis workflow, you must have these three components installed.

## Running locally post installation

1. `mongod --dbpath [desired_db_path]` where desired_db_path is a path on the local filesystem
2. `cd linguine-node && npm start`
3. `cd linguine-python && python -m linguine.webserver`

All logging is done on standard system output. For deployment instructions to a prod server, take a look at the [deployment page.](https://github.com/Pastafarians/linguine/wiki/Deployment)
