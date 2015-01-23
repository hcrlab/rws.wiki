Put the deployment version of the site in /var/ros/rws and configure it appropriately with secrets.py, gitkit, etc.

The rest of this document is more or less following the instructions for [deploying Flasking using mod_wsgi (Apache)](http://flask.pocoo.org/docs/0.10/deploying/mod_wsgi/). Apache is already set up and running as a service on the PR2.

1. Install mod_wsgi: `sudo apt-get install libapache2-mod-wsgi`
2. Create a file /var/www/rws/rws.wsgi, with contents shown below.
3. Create a file /etc/apache2/sites-enabled/rws, with contents shown below.
4. Restart apache: `sudo service apache2 restart`

## /var/www/rws/rws.wsgi
```python
import sys
sys.path.insert(0, '/var/ros/rws/src')
from main import app as application
```

## /etc/apache2/sites-enabled/rws
Note: I'm not sure if this is exactly right.
```ApacheConf
<VirtualHost *:80>
    ServerAdmin {Someone's email}
    ServerName {The site's host}

    WSGIDaemonProcess rws user={A special user for RWS} group={A special group for RWS} threads=5
    WSGIScriptAlias / /var/www/rws/rws.wsgi

    <Directory /var/www/rws>
        WSGIProcessGroup rws
        WSGIApplicationGroup %{GLOBAL}
        Order deny,allow
        Allow from all
    </Directory>

    ErrorLog /var/log/apache2/error.log
    LogLevel warn
</VirtualHost>
```