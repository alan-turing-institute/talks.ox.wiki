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









