## A first attempt, following [the instructions](https://github.com/alan-turing-institute/talks.ox#developers)

On a recent, fresh install of Raspbian. 

```sh
$ sudo apt-get install git
```

```sh
$ git clone https://github.com/alan-turing-institute/talks.ox.git
```

```sh
$ python --version
Python 2.7.16
```

```sh
$ sudo apt-get install virtualenv
$ sudo apt-get install sqlite
$ sudo apt-get install phantomjs
```

Okay, now I need to install Apache Solr, which needs Java. Apt lists three libraries for solr: `solr-common`, and then one has to pick one of `solr-tomcat` or `solr-jetty`. Oof. I'm going to skip this stage for now, and see what heppens.

**OMITTED** Installing solr

Okay, now I need to pip install the requirements.txt, but my system doesn't have pip, and the pip docs seem to advise against `get-pip.py`, instead recommending `virtualenv`. A further problem is that pip for Python 2 denies the existence of version 2.2.14 of Django as required by the requirements file. So I will also try Python 3.

```sh
$ cd talks.ox
$ virtualenv -p python3 .
$ source bin/activate
```

Nope:

```sh
pip install -r requirements.txt
Looking in indexes: https://pypi.org/simple, https://www.piwheels.org/simple
Collecting django-shibboleth
  Cloning https://github.com/birniefoxford/oxford-django-shibboleth.git (to revision patch-1) to /tmp/pip-install-lh4k5l1y/django-shibboleth_d06b4b128d7c4102b5a1ef70d47d94df
  WARNING: Generating metadata for package django-shibboleth produced metadata for project name oxford-django-shibboleth. Fix your #egg=django-shibboleth fragments.
ERROR: Requested oxford-django-shibboleth from git+https://github.com/birniefoxford/oxford-django-shibboleth.git@patch-1#egg=django-shibboleth (from -r requirements.txt (line 15)) has different name in metadata: 'oxford-django-shibboleth'
```








