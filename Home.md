# Robot web server

A web server that runs on a robot running ROS. It provides a platform for people to deploy web apps using [Robot web tools](http://robotwebtools.org/).

![Screenshot of robot web server home page.](https://raw.githubusercontent.com/hcrlab/rws/master/docs/images/rws_home.png)

## Introduction
RWS is implemented as a Flask website hosted on your robot. Once you log in, you can select from a number of apps to run. An app is a ROS catkin package that has the following:
* An launch/app.launch file.
* A &lt;name&gt; in package.xml
* An &lt;appname&gt; in the &lt;exports&gt; section of package.xml
* A www/ folder with an index.html, and other static HTML, CSS, Javascript, etc.

The server is configured to look in a particular catkin workspace for apps. Any packages that meet the above requirements are assumed to be RWS apps.

## Documentation

1. [Getting started with RWS](https://github.com/hcrlab/rws/wiki/Getting-started-with-RWS)
2. [How to make an RWS app](https://github.com/hcrlab/rws/wiki/How-to-make-an-RWS-app)
3. [Deploying to a PR2](https://github.com/hcrlab/rws/wiki/Deploying-to-a-PR2)