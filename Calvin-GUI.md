# Building an application in the CalvinGUI

Before going ahead and ordering a bunch of sensors and devices capable of running
Calvin (which of course we encourage you to do) you might want to try Calvin out
in a sandboxed environment. This will also suit as an introduction to the Calvin
GUI which is a great way to experiment with Calvin and to test different ways of
putting together applications before deploying them.

## Introduction to the GUI

In a web browser, goto [Calvin Development GUI](http://calvin.erdc.ericsson.net), you should
see the following welcome screen:


![intro_welcome](images/calvin_gui/intro_welcome.png)



### Start the Calvin GUI in a cloud sandbox (Not supported as of yet)
Running the Calvin GUI in a cloud sandbox is very straight forward. However,
it will not provide the same flexibility and configuration possibilities as
when running towards a local runtime.

- Choose __Try Calvin in cloud sandbox__ and press __Start__ and the GUI
will start.

### Start the Calvin GUI with a local runtime

As of version 1.1.0, the GUI can be enabled in a runtime using the `--gui`
flag. By default, the GUI is available on `http://localhost:8000`, but this can be changed using runtime flags `--gui-if` and `--gui-port`.

In prior versions, the following method can be used (and actually still works):

When trying out this for the first time, start Calvin from the directory `calvin/examples/ui_in_gui/` inside the distribution. This we make Calvin read the configuration file below at boot. The purpose of this config file is to set up a number of virtual devices that you can manipulate without the need to connect real devices.

__The config file calvin.conf contains the following information:__

    {
      "calvinsys": {
         "capabilities": {
             "sys.timer.once": {
                 "module": "sys.timer.Timer",
                 "attributes": {}
             },
             "sys.timer.repeating": {
                 "module": "sys.timer.Timer",
                 "attributes": {"repeats": true}
             },
             "io.light": {
               "module": "ui.Actuator",
               "attributes": {"ui_def": {"image":"KY-016", "control":{"sensor":false, "type":"boolean", "default":false}}}
             },
             "io.switch": {
               "module": "ui.Sensor",
               "attributes": {"ui_def": {"image":"KY-004", "control":{"sensor":true, "type":"boolean", "default":false}}}
             },
             "io.button": {
               "module": "ui.Sensor",
               "attributes": {"ui_def": {"image":"KY-004", "control":{"sensor":true, "type":"boolean", "default":0, "behaviour":"momentary"}}}
             },
             "io.tiltswitch": {
               "module": "ui.Sensor",
               "attributes": {"ui_def": {"image":"KY-020", "control":{"sensor":true, "type":"boolean", "default":false}}}
             },
             "io.lightbreaker": {
               "module": "ui.Sensor",
               "attributes": {"ui_def": {"image":"KY-010", "control":{"sensor":true, "type":"boolean", "default":false}}}
             },
             "io.buzzer": {
                 "module": "ui.Actuator",
                 "attributes": {"ui_def": {"image":"KY-006", "control":{"sensor":false, "type":"int", "default":false, "behaviour":"audio"}}}
             },
             "io.pwm": {
                 "module": "ui.Actuator",
                 "attributes": {"ui_def": {"image":"KY-Generic", "control":{"sensor":false, "type":"float", "default":0}}}
             },
             "io.temperature": {
               "module": "ui.TriggeredSensor",
               "attributes": {"ui_def": {"image":"KY-001", "control":{"sensor":true, "type":"float", "min":-20.0, "max":120.0, "default":20.0}}}
             },
             "io.humidity": {
               "module": "ui.TriggeredSensor",
               "attributes": {"ui_def": {"image":"KY-015", "control":{"sensor":true, "type":"float", "min":0.0, "max":100.0, "default":60.0}}}
             },
             "io.distance": {
               "module": "ui.TriggeredSensor",
               "attributes": {"ui_def": {"image":"Distance", "control":{"sensor":true, "type":"float", "min":0.0, "max":4.0, "default":2.0}}}
             },
             "io.stdout": {
               "module": "ui.StandardOut",
               "attributes": {"ui_def": {"control":{"type":"console"}}}
             }
          }
       }
    }

This config file informs the runtime that specific UI components are available for
a number of actors in the GUI. Without it the GUI wont be able to represent any
hardware components. More information about calvin configurations [here](https://github.com/EricssonResearch/calvin-base/wiki/Configuration).

__Start a local runtime:__
- In a terminal, `cd` to the directory `calvin/examples/ui_in_gui/` and run the following commands: 

        $csruntime --host 127.0.0.1 --port 5000 --controlport 5001 --name local_runtime

 __Note!__ _Make sure to start the runtime from a directory containing the
 calvin.conf file above._


- Back to the Welcome Screen in the web browser, Choose __I have Calvin running on this machine__ and press __Start__ and the GUI
will start.


### The GUI workspace
![intro_workspace](images/calvin_gui/intro_workspace.png)

1. __Actorstore__: All available actors are listed under there respective categories.
Click on a category to see its actors.

2. __Documentation__: When selecting an item in the actor store the documentation
for the currently selected item will be shown in this frame.

3. __Canvas__: The canvas is the workspace, where dropped actors can be connected
into applications. At the top of the canvas is a popup showing the current project.
It is possible to have more than one project at the same time. Commands like “Run”
and “Stop” from the project menu, and “Save” and “Open” from the file menu will
operate on the currently active project.

4. __Inspector__: When selecting an actor placed in the canvas area the inspector
will be populated with relevant information about the actor, for a non running
application, init parameters and name of the actor can be set. For a running
application this is the place to migrate an actor to another runtime.

5. __Runtime overview__: All available runtimes are presented here together with
the capabilities of the runtime. This information is useful when migrating an
actor to another runtime.


## Example 1: Hello World

Lets start with a simple Hello World application with a small twist (migration)

### A Constant
First, create a constant actor which will initiate a message. 

- Pick the actor __Constant__ found in category __std__ in the __ActorStore__,
drag and drop it in the Canvas area.
![hello_constant](images/calvin_gui/hello_constant.png)


The red dot in the corner of the actor indicates that one or more arguments needs
to be initiated for the actor.

When an actor is selected in the Canvas, information about ports and requirements
will be shown in the Inspector, in addition, arguments for initiating the actor are
visible.

- Select the __Constant__ actor by clicking on it.
- In the inspector frame, initiate the __data__ argument with __"Hello World!"__
_Note! String arguments must be quoted, i.e. enclosed in __""__._
- It is good practice to name the actors in the application according to their
purpose. Change the name of the actor to e.g. Greeter.

![hello_inspect_constant](images/calvin_gui/hello_inspect_constant.png)


### A Print
To print the constant to the console we need to add a __Print__ actor. The
__Print__ actor can be found in the category __io__ in the __ActorStore__.

- Drag and drop a __Print__ actor next to the __Constant__ actor.

![hello_greet_print](images/calvin_gui/hello_greet_print.png)

### A Delay
The __Constant__ actor will send tokens in a continues stream. To be able to
distinguish each print a delay is needed.

- From the category __std__, drag and drop a __ClassicDelay__ or a __Delay__ actor
between the __Print__ and __Constant__ actors.
![hello_add_delay](images/calvin_gui/hello_add_delay.png)
- Change the Value of the delay to 1 second by selecting the __ClassicDelay__ actor and
updating the Value in the Inspector to 1.
- Also change the name of the actor as you see fit.

![hello_inspect_delay](images/calvin_gui/hello_inspect_delay.png)


### Connect the actors

The application is now almost ready, but for data to flow between the actors their
ports need to be connected.

To connect an output port (on right hand side of actor) to an input port (left
hand side of actor), simply click-and-hold a port, then drag to another port, and
release. Now there should be a visible connection between the actors.

To remove a connection, drag from the input port and release anywhere on the
canvas (not on another port).

- __Connect the actors.__

![hello_connection](images/calvin_gui/hello_connection.png)


### Start the application

- __Start the application by clicking Run in the Project menu__

![hello_run](images/calvin_gui/hello_run.png)

The application is now running and a new window containing a representation for
the terminal will pop up, if it doesn't please refer to the
[Troubleshooting section](#troubleshooting) section.
![hello_running](images/calvin_gui/hello_running.png)


## Migrating actors between runtimes

Migrating actors is one of the key features of Calvin. Migrating an actor between
runtimes are very intuitive from the Calvin GUI.

Lets start with migrating the __Print__ actor and verify that the prints
currently residing in the GUI representation of a terminal moves to a local
terminal instead.


### Start a new runtime
Regardless whether the application is running in a sandboxed environment or on a
local runtime, one more runtime is needed. This time the runtime shall use the
default `stdout_plugin` and therefor no __calvin.conf__ file is needed. Make
sure the new runtime isn't started from a directory from which it can find the
calvin.conf file. See how calvin configurations are found by the runtime in [Configuration basics](https://github.com/EricssonResearch/calvin-base/wiki/Configuration#some-basics).

- In a new terminal run the following command: 

        $csruntime --host 127.0.0.1 --port 5002 --controlport 5003 --name another_runtime

### Migrate the Print actor
- Go back to the Calvin GUI and start the application if not already running.
- Select the __Print__ actor, in the __Inspector__ a drop down meny is available.

![hello_migrate](images/calvin_gui/hello_migrate.png)

- Select __`another_runtime`__ from the meny.
- The Print component will disappear from the Device Simulation window.

![hello_migrated](images/calvin_gui/hello_migrated.png)

- The __Print__ actor has migrated to the new terminal and the prints can now
be seen there instead.

![hello_migrate_terminal](images/calvin_gui/hello_migrate_terminal.png)


### Migrate back and forth
- Test to migrate the __Print__ actor back and forth between the runtimes.
- The other actors can be migrated in the same manner.
- Above the actors the runtime in which the actor currently resides is labeled,
in addition migration status is stated during migration.

![hello_runtime_label](images/calvin_gui/hello_runtime_label.png)


### Save an application

An application can be saved for future development or...

- Stop the application if it is running.

![general_stop](images/calvin_gui/general_stop.png "stop")

- Save it.

![general_save_as](images/calvin_gui/general_save_as.png "save_as")

- Pick a name for the project.

![general_save_popup](images/calvin_gui/general_save_popup.png "save_popup")

Now the application will be available for running or continues work in the
future.

__When creating large application, saving the project continuously is highly
recommended.__

## Example 2: Button and Light

In the following example a simple application for controlling a light with a
button is introduced. The application will comprise two actors, a __Button__
actor and a __Light__ actor.

- Start with creating a new project.


![general_new_project](images/calvin_gui/general_new_project.png "new_project")


### The Actors

- From the category __io__, drag and drop one __Button__ actor and one __Light__
actor to the Canvas area.
- These actors have no arguments which needs to be initiated. However, the name
of the actors can be changed in the same manner as for the actors in Example 1.
- Connect the actor ports


![light_connected](images/calvin_gui/light_connected.png "light_connected")


### Start the application

- Start the application as earlier described.

A new window containing a representation of both the __Button__ and __Light__
components will pop up.
![light_components](images/calvin_gui/light_components.png "light_components")

- Try the application out by clicking the __Button__ representation and see
what happens with the __Light__ representation.


### Migrate the actors to a Raspberry Pi
The next step is to migrate the actors to a Raspberry Pi and try the application
with real hardware. _(To be continued...)_


## Troubleshooting

### No device representation is seen in the GUI

If running Calvin on a local or remote machine as opposed to running in a
sandboxed environment, make sure the runtime have access to a calvin.conf
file which specifies capabilities such that the actors can be represented
in the Calvin GUI. See [calvin.conf](https://github.com/EricssonResearch/calvin-base/blob/develop/calvin/examples/ui_in_gui/calvin.conf)
in the __`ui_in_gui`__ example in Calvin.


### Strange output from application

Make sure no old application is running in the background by stopping all
applications before trying to run the application again.

![general_stop_all](images/calvin_gui/general_stop_all.png "stop_all")


### All settings are correct but it still doesn't work

A simple way of debugging an application is to place an Identity actor between
two actors in the application. The argument dump needs to be initiated to true.
All tokens flowing trough the Identity actor will then be logged to the terminal
window before continuing to the next actor. This approach might at least give a
hint about where the problem occur.