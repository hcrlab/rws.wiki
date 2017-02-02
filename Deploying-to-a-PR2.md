Put the deployment version of the site in /var/ros/rws and configure it appropriately.

The rest of this document is more or less following the instructions for [deploying Flask using mod_wsgi (Apache)](http://flask.pocoo.org/docs/0.10/deploying/mod_wsgi/). Apache is already set up and running as a service on the PR2.

1. Install mod_wsgi: `sudo apt-get install libapache2-mod-wsgi` and enable it with `sudo a2enmod wsgi`.
2. Create a file /var/www/rws/rws.wsgi, with contents shown below.
3. If /etc/apache2/sites-enabled/ has a file called webui, delete it.
4. Create a file /etc/apache2/sites-available/rws.conf, with contents shown below.
5. Run `sudo a2ensite rws`
5. You may need to disable the default site with `sudo a2dissite 000-default`
5. Edit /etc/apache2/envvars, with contents shown below.
6. Initialize the rws account (which Apache runs as) with ROS stuff
7. Restart apache: `sudo apache2ctl restart`

## /var/www/rws/rws.wsgi
```python
import sys
sys.path.insert(0, '/var/ros/rws/src')
from production_server import app as application
```

## /etc/apache2/sites-enabled/rws.conf
```ApacheConf
<VirtualHost *:80>
    ServerAdmin admin@university.edu
    ServerName robot.university.edu
    ServerAlias robot

    WSGIScriptAlias / /var/www/rws/rws.wsgi
    ErrorLog /var/ros/rws_error.log
    LogLevel info
    CustomLog /var/ros/access.log combined

    DocumentRoot /var/ros/rws/frontend/dist
    <Directory /var/ros/rws/frontend/dist>
        Order allow,deny
        Allow from all
    </Directory>
</VirtualHost>
```

## /etc/apache2/envvars
Note: On the PR2, this file already mostly exists. Delete the line about webui if it exists. Add a line which sources your catkin_ws after the line which sources the ROS setup.sh: `. /var/ros/catkin_ws/devel/setup.bash`.

This is assuming that in the production version of your site, the catkin_ws is in /var/ros/catkin_ws.

```bash
# envvars - default environment variables for apache2ctl

# this won't be correct after changing uid
unset HOME

# for supporting multiple apache2 instances
if [ "${APACHE_CONFDIR##/etc/apache2-}" != "${APACHE_CONFDIR}" ] ; then
   SUFFIX="-${APACHE_CONFDIR##/etc/apache2-}"
else
   SUFFIX=
fi

# Since there is no sane way to get the parsed apache2 config in scripts, some
# settings are defined via environment variables and then used in apache2ctl,
# /etc/init.d/apache2, /etc/logrotate.d/apache2, etc.
export USER=www-data # ROS user
export APACHE_RUN_USER=www-data
export APACHE_RUN_GROUP=www-data
export APACHE_PID_FILE=/var/run/apache2$SUFFIX.pid
export APACHE_RUN_DIR=/var/run/apache2$SUFFIX
export APACHE_LOCK_DIR=/var/lock/apache2$SUFFIX
# Only /var/log/apache2 is handled by /etc/logrotate.d/apache2.
export APACHE_LOG_DIR=/var/log/apache2$SUFFIX

. /opt/ros/indigo/setup.sh
. /var/ros/rws_catkin_ws/devel/setup.sh

export ROS_PYTHON_PATH=${ROS_ROOT}/core/roslib/src/
export PYTHON_PATH=$PYTHON_PATH:/opt/ros/indigo/lib/python2.7/dist-packages # This may be needed for "import rosnode" to work
export ROS_VAR_DIR=/var/ros/www
export ROS_ENV_LOADER=/opt/ros/indigo/env.sh
```

## Setting up the rws account
1. Create the user with `sudo adduser rws`
2. Set up SSH keys when prompted.
3. Run `rosdep update`
4. Add lines to .bashrc according to the [PR2 guide](https://github.com/hcrlab/wiki/blob/master/development_environment_setup/pr2.md)