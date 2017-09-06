**Note:** These instructions have been tested at different times on a PR2, Fetch and Turtlebot, but there may be slight variations required to run on each robot.

## 1. Copy RWS to a system folder
- Put the deployment version of the site in `/var/ros/rws` and configure it as described in [[Getting started with RWS]].
- Consider running `chown root:users -R /var/ros/rws` and `chmod 775 -R /var/ros/rws` as needed.

## 2. Configure Apache
The rest of this document is more or less following the instructions for [deploying Flask using mod_wsgi (Apache)](http://flask.pocoo.org/docs/0.10/deploying/mod_wsgi/). Apache is already set up and running as a service on the PR2.

1. Install mod_wsgi: `sudo apt-get install libapache2-mod-wsgi` and enable it with `sudo a2enmod wsgi`.
2. Create a file /var/www/rws/rws.wsgi, with contents shown below.
3. If /etc/apache2/sites-enabled/ has a file called webui, delete it.
4. Create a file /etc/apache2/sites-available/rws.conf, with contents shown below.
5. Run `sudo a2ensite rws`
6. You may need to disable the default site with `sudo a2dissite 000-default`
7. Edit /etc/apache2/envvars, with contents shown below.
8. Initialize the rws account (which Apache runs as) with ROS stuff
   1. Create the user with `sudo adduser rws`
   2. Set up SSH keys if prompted.
   3. Run `rosdep update`
   4. (Probably not necessary but worth trying if it doesn't work): Add lines to .bashrc according to the [PR2 guide](https://github.com/hcrlab/wiki/blob/master/development_environment_setup/pr2.md)
9. Restart apache: `sudo apache2ctl restart`

### /var/www/rws/rws.wsgi
```python
import sys
sys.path.insert(0, '/var/ros/rws/src')
from production_server import app as application
```

### /etc/apache2/sites-enabled/rws.conf
```ApacheConf
<VirtualHost *:80>
    ServerAdmin admin@university.edu
    ServerName robot.university.edu
    ServerAlias robot

    WSGIDaemonProcess rws user=rws threads=1
    WSGIScriptAlias / /var/www/rws/rws.wsgi

    <Directory /var/www/rws>
        WSGIProcessGroup rws
        WSGIApplicationGroup %{GLOBAL}
        Order deny,allow
        Allow from all
    </Directory>

    ErrorLog /var/ros/rws_error.log
    LogLevel info
    CustomLog /var/ros/access.log combined
</VirtualHost>
```

### /etc/apache2/envvars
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
export PYTHONPATH=$PYTHONPATH:/opt/ros/indigo/lib/python2.7/dist-packages # This may be needed for "import rosnode" to work
export ROS_VAR_DIR=/var/ros/www
export ROS_ENV_LOADER=/opt/ros/indigo/env.sh
```

## 3. Create a catkin workspace
In this document, we assume that the catkin workspace for the RWS will be at `/var/ros/rws_catkin_ws`.
Create this directory.
Since this typically requires `sudo`, you should use change ownership and permissions on this directory as appropriate.
For example:
```
sudo mkdir /var/ros/rws_catkin_ws
sudo chown -R jstn:users /var/ros/rws_catkin_ws
sudo chmod -R 775 /var/ros/rws_catkin_ws
```

To initialize the catkin workspace, edit your .bashrc so that it does not source any catkin workspaces other than the system install. For example:

```diff
source /opt/ros/indigo/setup.bash
+ #source ~/catkin_ws/devel/setup.bash
- source ~/catkin_ws/devel/setup.bash
```

Then, initialize the catkin workspace:
```
cd /var/ros/rws_catkin_ws
mkdir src
catkin init
```

## 4. (PR2 only) Clone RWS again
If you are using RWS on a PR2, clone RWS into the catkin workspace you just created:

```
cd /var/ros/rws_catkin_ws/src
git clone git@github.com:hcrlab/rws.git
```

This second copy of RWS doesn't actually do anything, but it contains config files in its `config` and `launch` folders that are useful on the PR2.
Specifically, the PR2 has an issue where `robot_pose_ekf` may publish a tilted transform between `odom_combined` and `base_footprint`, which can cause MoveIt to incorrectly calculate IK.
RWS contains a modified copy of the PR2 SRDF from `pr2_moveit_config` which ignores the `odom_combined` transform by eliminating the "virtual" joint connecting `odom_combined` with `base_footprint`.

Using this SRDF fixes the incorrect IK problem.
However, a consequence of this is that you cannot use MoveIt to plan with the base or to do whole-body planning.
If your PR2 does not have issues with `robot_pose_ekf`, or if you don't want to use our MoveIt configuration, you can skip this step. 

## Usage and maintenance
### When and how to restart RWS
If you add/remove apps or update RWS itself, then you need to restart the server:
```
sudo apache2ctl stop
sudo apache2ctl start
```
Note that stopping RWS will kill the bringup launch file, and starting it will run the bringup launch file.

If you edit a ROS node launched by an RWS app, then you do not need to restart RWS.
However, you need to restart the app by clicking on the X icon next to its name in the web interface.

If you edit a frontend web interface for an RWS app, you do not need to restart RWS.
However, you may need to turn your cache off before you see the updated change.
You can do this in the Chrome DevTools by clicking on "Disable cache" under the "Networking" tab.

### Debugging apps
Error logs can appear in a number of different places (sorry about that).

- They may appear in a typical ROS logging directory, such as `~/.ros/log/<rosparam get run_id>`.
- They may be in `/var/ros/rws_error.log` (mostly errors with RWS itself will appear here)
- They may also be in a typical Apache logging directory such as `/var/log/apache2/error.log`