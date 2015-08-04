## Get the code
RWS runs on Python 2.7. It's recommended that you use ROS Hydro.

```bash
cd ~/catkin_ws/src
git clone git@github.com:hcrlab/rws.git
```

Ask Justin for a copy of secrets.py, or make your own secrets.py (described below).

## Install requirements
Install libffi, which is needed for the Python requirements.
```bash
sudo apt-get install libffi-dev
```

Install the required Python packages.
```bash
cd rws
sudo pip install -r requirements.txt
```

Finally, install [rosbridge_server](http://wiki.ros.org/rosbridge_server) if you don't already have it.
```bash
sudo apt-get install ros-hydro-rosbridge-suite
```

Building the frontend requires Node, Grunt, Yeoman, and the Polymer generator:
```bash
cd frontend
npm install -g yo bower grunt-cli generator-polymer # Install Bower, Grunt, Yeoman, and the Polymer generator
bower install && npm install # Install packages.
grunt # Build the frontend.
```

## Set up user authentication
For user authentication, you will need a private key and config file that works with the [Google Identity Toolkit](https://developers.google.com/identity-toolkit/quickstart/python). You can obtain a copy of one by asking Justin. Or, you can follow their [quickstart guide](https://developers.google.com/identity-toolkit/quickstart/python) and generate your own.

Once you have these files (gitkit-server-config.json and a P12 file), put them in the `resources/gitkit` folder.

## Set up an app
RWS looks in a particular catkin_ws folder for apps. The location of this folder can be specified in secrets.py (described below), but you will need to create it first. For example:
```bash
mkdir -p ~/rws/catkin_ws/src
cd ~/rws/catkin_ws/src
catkin_init_workspace
cd ..
catkin_make
```

A sample app you can put in the catkin workspace is [Say something](https://github.com/hcrlab/say_something).
```bash
cd ~/rws/catkin_ws/src
git clone git@github.com:hcrlab/say_something.git
cd ..
catkin_make
```

Refer to the repo for the app you're installing for further installation instructions.

## Configuration
You will need to create a secrets.py file in the same folder as main.py. secrets.py is kept out of this repository, and it may change. Currently, it must be a file that defines the following constants:
* SERVER_ORIGIN: The protocol, server, and port of the server. For example, `'pr2.university.edu:5000'` or `'localhost:5000'`
* HOST_NAME: The hostname from SERVER_ORIGIN. For example, `'pr2.university.edu'` or `'localhost'`.
* GITKIT_SERVER_CONFIG_PATH: Location on the file system where your gitkit-server-config.json is. For example, `/home/rosie/gitkit/gitkit-server-config.json`
* BROWSER_API_KEY: The browser API key from the Google Identity Toolkit instructions (`'AIza...'`)
* ALLOWED_USERS: A list of email addresses of allowed users. As part of the Google Identity Toolkit, you can set up GMail, Yahoo, Facebook, etc. For example, `['user1@gmail.com', 'user2@university.edu']`
* CATKIN_WS: The path to a catkin workspace you'd like to search for apps. For example, `/home/rosie/rws/catkin_ws`

You can obtain a copy of secrets.py from Justin. Otherwise, see [example_secrets.py](https://github.com/hcrlab/rws/blob/master/src/example_secrets.py) for an example of what secrets.py should look like.

In config.py, edit the `ROBOT_NAME` variable to be the name of your robot. It will become the title of the web page and will be shown throughout. `ACTIVE_USER_FILE` is a PR2-specific location which shouldn't need to be changed if you are on a PR2.

## Running
First, source the catkin workspace that contains all your apps:
```bash
source /dir/to/rws/catkin_ws/devel/setup.bash
```
Do this before you running RWS, or just add it to your .bashrc for convenience.

Run `python development_server.py`.

Visit your site at localhost:5000.

## Testing
Run unit tests with `python -m unittest discover` inside of the rws/src directory.