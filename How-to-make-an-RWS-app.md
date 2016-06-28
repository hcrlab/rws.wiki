An RWS app is a catkin package:
```
cd catkin_ws/src
catkin_create_pkg my_app rospy
```

RWS will use the package name as an internal name for your app. Eventually, people will access your app by going to `http://c1.university.edu/app/my_app`, so just be sure my_app has a suitable name.

You will need to add a human-friendly name with an `<appname>` element in the `<exports>` section of your package.xml:
```xml
<exports>
  <appname>My App</appname>
</exports>
```

Create a launch/app.launch file and a www/index.html file:
```
mkdir launch
touch launch/app.launch
mkdir www
touch www/index.html
```

When someone visits your app, and your app isn't already running, RWS will use your launch file by simply running `roslaunch app.launch`. So, your app.launch should include everything that is needed for your app to work, except for the things you expect to already be running on the robot (rosbridge is one of these, see the "Running" instructions below).

Your app.launch should push all nodes you need into a namespace named after your app, like so:
```xml
<launch>
  <group ns="say_something">
    <node name="sound_play_tts" pkg="say_something" type="tts_node.py" />
    <node name="sound_play_node" pkg="sound_play" type="soundplay_node.py" />
  </group>
</launch>
```

This prevents your nodes from having a name conflict with another app's nodes, which causes the nodes to shut down.
See [What to put in app.launch](https://github.com/hcrlab/rws/wiki/What-to-put-in-app.launch) for more advice.

You can put any kind of static files in the www/ directory. When a user clicks on your app's name on the website, RWS will inject your index.html into an iframe on the page, and serve any other files in www/ statically.

The websocket URL for the robot is:
```js
var websocketUrl = (function() {
  var hostname = window.location.hostname;
  var protocol = 'ws:';
  if (window.location.protocol === 'https:') {
    protocol = 'wss:';
  }
  return protocol + '//' + hostname + ':9090';
})();
```

So if RWS is accessed via `http://robot.university.edu/`, then the websocket URL is `ws://robot.university.edu:9090`.

You can develop your app locally by running your app.launch, launching rosbridge_webserver, and visiting your index.html. When you want to install it on the robot, just copy it to the catkin_ws on the robot that RWS is monitoring and build your package.
You will need to restart the web server with `sudo service apache2 reload`

## Recommended style
For consistency with other RWS apps, we recommend the following style:
- The app should have a height of 100%
- The background color should be `#fafafa`
- RWS will display the app name in the top bar, so you don't need to state your app's name in your index.html

These are just guidelines.
You should choose a style that makes the most sense for your app.