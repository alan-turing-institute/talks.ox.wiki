Notes on the structure and organisation of the code

## Dependencies

From `requirements.txt`:

```
Django==2.2.14 .............. Web framework             
pytz                          Timezones
pyaml ....................... YAML serialisation
djangorestframework==3.9.4    REST
djangorestframework-xml ..... "
djangorestframework-jsonp     "
icalendar==3.6.2 ............ iCalendar
setuptools==18.5              Manage Python packages
requests[security] .......... HTTP library
pysolr==3.2.0                 Interface to Apache Solr (an enterprise search tool)
django-haystack ............. Modular search for Django 
django-bootstrap-form==3.4    Bootstrap integration
psycopg2 .................... Postgres adapter
raven==6.10.0                 Interface to Sentry (performance monitoring)
git+https://github.com/birniefoxford/oxford-django-shibboleth.git@patch-1#egg=django-shibboleth
............................. Django interface to Shibboleth
python-ldap                   LDAP server access
django-reversion==2.0.13 .... "version control for model instances"
textile==2.2.1                Textile markup language
django-cors-headers==2.5.0 .. Handle HTTP headers for Cross-Origin Resource Sharing
```