[WSGI](http://wsgi.org/wsgi/) is the Web Server Gateway Interface. It is a specification for web servers and application servers to communicate with web applications. It is a Python standard, described in detail in PEP 333.

To run Karrigell with WSGI behing Apache, download the appropriate Apache module for Python 3.x on WSGI [downloads page](http://code.google.com/p/modwsgi/downloads/list) and save it in the modules directory under the name _mod_wsgi-py3.so_.

The edit the Apache configuration file (httpd.conf):

- in section "# Dynamic Shared Object (DSO) Support", add the line 

```pythonLoadModule wsgi_module modules/mod_wsgi-py3.so```

- after the line `DocumentRoot`, add this line : 

```pythonWSGIScriptAlias / "C:/Karrigell-Python3/cgi-test/wsgi/Karrigell-wsgi.py"``` 

(replace by the actual path to _Karrigell-wsgi.py_. It is located in the directory _wsgi_ of the Karrigell distribution)
