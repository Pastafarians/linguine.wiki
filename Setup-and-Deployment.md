# Deploying Linguine

Linguine **should** work on all Unix/Linux environments, but production environments have only been tested on Linux environments. The Python wrapper for Stanford CoreNLP is not compatible with Windows environments, which prevents operations that require CoreNLP from completing if deployed on Windows systems..

## Dependencies

* Nodejs
* Npm
* Python 3.4
* MongoDB
* [NLTK Punkt model]
* Stanford Corenlp 3.6


## Installing Linguine-Node

### Ubuntu 14.04
All of these commands were run from the main directory of this project.  Some of them do not need to be run from there, but some do.  For the sake of making this easy, just run all of them from there.

#### Install nodejs
1. `curl --silent --location https://rpm.nodesource.com/setup | bash -`
1. `sudo yum install nodejs`

#### Install npm
1. `sudo apt-get install npm`

#### Install mongodb
1. `sudo yum install mongodb-org`
2. Ensure that mongodb is running by issuing the command `service mongod status`.

#### Set environment variable to development
1. `export NODE_ENV=developent`

#### Install bower
1. `sudo npm install -g bower`

#### Install gulp
1. `sudo npm install -g gulp`

#### Building and starting the service
1. `sudo npm install`
2. `bower install` You may have to change owners for your `configstore` directory since you cannot run `bower` as sudo.  If so, simply run `sudo chown -R username /home/username/.config/configstore`.
3. During bower install, you may be asked to choose a version of `angular`.  choose the version required by `linguine-node`.
4. `gulp build`
5. `npm start`
6. Navigate to http://localhost:3000 and you should finally see the site up and running!

## Installing Linguine-Python

1. install stanford CoreNLP module following docs [here.](https://github.com/Pastafarians/linguine/wiki/Stanford-CoreNLP-Installation) 
2. `sudo pip install -r requirements.txt`
3. `python -m textblob.download_corpora`
4. `python -m linguine.webserver`

To run tests:

1. `sudo pip install -r requirements.txt`
2. `nosetests` #Requires 'nose' to work properly. Check out https://nose.readthedocs.org/en/latest/ if it's not working for you

Note: running the program from a directory other than the linguine-python root directory will cause directory linking errors.

## Install Stanford CoreNLP Pywrapper