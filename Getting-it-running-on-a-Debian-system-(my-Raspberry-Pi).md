## A first attempt, following [the instructions](https://github.com/alan-turing-institute/talks.ox#developers)

On a recent, fresh install of Raspbian. 

```sh
$ sudo apt-get install git
```

```sh
$ git clone https://github.com/alan-turing-institute/talks.ox.git
$ git checkout -b patch-turing 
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

**OMITTED**: Installing solr

Okay, now I need to pip install the requirements.txt, but my system doesn't have pip, and the pip docs seem to advise against `get-pip.py`, instead recommending `virtualenv`. A further problem is that pip for Python 2 denies the existence of version 2.2.14 of Django as required by the requirements file. So I will also try Python 3.

```sh
$ cd talks.ox
$ virtualenv -p python3 .
$ source bin/activate
```

Now we're supposed to pip install the requirements, but that fails on the installation of `oxford-django-shibboleth`. The problem seems to be that it's installing a patched version and there is some metadata conflict. I've replaced the line
```
git+https://github.com/birniefoxford/oxford-django-shibboleth.git@patch-1#egg=django-shibboleth
```
in `requirements.txt` with the line
```
git+https://github.com/ox-it/oxford-django-shibboleth.git#egg=oxford-django-shibboleth
```

Finally:
```sh
$ pip install -r requirements.txt
$ pip install -r requirements_dev.txt
```

Well ... the first one works. But ...
```python
Collecting robotframework==2.8.6
  Downloading robotframework-2.8.6.tar.gz (378 kB)
     |████████████████████████████████| 378 kB 9.3 MB/s 
    ERROR: Command errored out with exit status 1:
     command: /home/pi/talks.ox/bin/python3 -c 'import sys, setuptools, tokenize; sys.argv[0] = '"'"'/tmp/pip-install-kr7q500k/robotframework_c2ee600194e244709eb13f01170a9925/setup.py'"'"'; __file__='"'"'/tmp/pip-install-kr7q500k/robotframework_c2ee600194e244709eb13f01170a9925/setup.py'"'"';f=getattr(tokenize, '"'"'open'"'"', open)(__file__);code=f.read().replace('"'"'\r\n'"'"', '"'"'\n'"'"');f.close();exec(compile(code, __file__, '"'"'exec'"'"'))' egg_info --egg-base /tmp/pip-pip-egg-info-w4qxn2fq
         cwd: /tmp/pip-install-kr7q500k/robotframework_c2ee600194e244709eb13f01170a9925/
    Complete output (6 lines):
    Traceback (most recent call last):
      File "<string>", line 1, in <module>
      File "/tmp/pip-install-kr7q500k/robotframework_c2ee600194e244709eb13f01170a9925/setup.py", line 44
        for directory in 'rebot', 'libdoc', 'testdoc', 'lib', 'common'
                                ^
    SyntaxError: invalid syntax
    ----------------------------------------
ERROR: Command errored out with exit status 1: python setup.py egg_info Check the logs for full command output.
```

## Conclusion

Three times is enemy action, so that's it for me, I think.









