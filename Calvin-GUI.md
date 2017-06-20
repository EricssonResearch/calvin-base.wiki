# Building an application in the CalvinGUI

Before going ahead and ordering a bunch of sensors and devices capable of running
Calvin (which of course we encourage you to do) you might want to try Calvin out
in a sandboxed environment. This will also suit as an introduction to the Calvin
GUI which is a great way to experiment with Calvin and to test different ways of
putting together applications before deploying them.


## Introduction to the GUI

In a web browser, goto [Calvin Development GUI](http://94.246.117.105), you should
see the following welcome screen:
![intro_welcome](https://user-images.githubusercontent.com/9357244/27337908-10db5c04-55d4-11e7-89d8-be53ce572d73.png)


### Start the Calvin GUI in a cloud sandbox (Not supported as of yet)
Running the Calvin GUI in a cloud sandbox is very straight forward. However,
it will not provide the same flexibility and configuration possibilities as
when running towards a local runtime.

- Choose __Try Calvin in cloud sandbox__ and press __Start__ and the GUI
will start.

### Start the Calvin GUI with a local runtime


__First, create a file named calvin.conf containing the following:__

    {
      "global": {
        "distance_plugin": "platform/ui_impl",
        "environmental_sensor_plugin": "platform/ui_impl", 
        "stdout_plugin": "ui_impl"
      },
      "calvinsys": {
         "capabilities": [
           {
             "name": "io.led",
             "module": "ui.Actuator",
             "attributes": {}
           },
           {
             "name": "io.switch",
             "module": "ui.Sensor",
             "attributes": {}
           },
           {
             "name": "sensors.humidity",
             "module": "ui.PollingSensor",
             "attributes": {"ui_def": {"image":"KY-004", "control":{"sensor":true, "type":"float", "min":0.0, "max":100.0, "default":60.0}}}
           }
         ]
       }
    }
    
This config file informs the runtime that specific UI components are available for
a number of actors in the GUI. Without it the GUI wont be able to represent any
hardware components. More information about calvin configurations [here](https://github.com/EricssonResearch/calvin-base/wiki/Configuration).

__Start a local runtime:__
- In a terminal run the following command: 

        $csruntime --host 127.0.0.1 --port 5000 --controlport 5001 --name local_runtime

 __Note!__ _Make sure to start the runtime from a directory containing the
 calvin.conf file just created._


- Back to the Welcome Screen in the web browser, Choose __I have Calvin running on this machine__ and press __Start__ and the GUI
will start.


### The GUI workspace
![intro_workspace](https://user-images.githubusercontent.com/9357244/27337909-10dc6630-55d4-11e7-9b5d-5ee642b0742d.png)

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


## Hello World example

Lets start with a simple Hello World application with a small twist (migration)

### A Constant
First, create a constant actor which will initiate a message. 

- Pick the actor __Constant__ found in category __std__ in the __ActorStore__,
drag and drop it in the Canvas area.
![hello_constant](https://user-images.githubusercontent.com/9357244/27337895-10a69ff0-55d4-11e7-8873-34509ad68b21.png)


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

![hello_inspect_constant](https://user-images.githubusercontent.com/9357244/27337899-10ade418-55d4-11e7-8340-77f9f47c68ac.png)


### A Print
To print the constant to the console we need to add a __Print__ actor. The
__Print__ actor can be found in the category __io__ in the __ActorStore__.

- Drag and drop a __Print__ actor next to the __Constant__ actor.

![hello_greet_print](https://user-images.githubusercontent.com/9357244/27337897-10a8c37a-55d4-11e7-93e4-9e9903ccbda0.png)

### A Delay
The __Constant__ actor will send tokens in a continues stream. To be able to
distinguish each print a delay is needed.

- From the category __std__, drag and drop a __ClassicDelay__ or a __Delay__ actor
between the __Print__ and __Constant__ actors.
![hello_add_delay](https://user-images.githubusercontent.com/9357244/27337896-10a78bae-55d4-11e7-861c-52cd0f093341.png)
- Change the Value of the delay to 1 second by selecting the __ClassicDelay__ actor and
updating the Value in the Inspector to 1.
- Also change the name of the actor as you see fit.

![hello_inspect_delay](https://user-images.githubusercontent.com/9357244/27337900-10b1d65e-55d4-11e7-90c5-4a8b16cf7932.png)


### Connect the actors

The application is now almost ready, but for data to flow between the actors their
ports need to be connected.

To connect an output port (on right hand side of actor) to an input port (left
hand side of actor), simply click-and-hold a port, then drag to another port, and
release. Now there should be a visible connection between the actors.

To remove a connection, drag from the input port and release anywhere on the
canvas (not on another port).

- __Connect the actors.__

![hello_connection](https://user-images.githubusercontent.com/9357244/27337898-10ac9b62-55d4-11e7-9e3d-80b47324c3f7.png)


### Start the application

- __Start the application by clicking Run in the Project menu__

![hello_run](https://user-images.githubusercontent.com/9357244/27337906-10cf6a8e-55d4-11e7-9733-34cd6d387e0e.png)

The application is now running and a new window containing a representation for
the terminal will pop up, if it doesn't please refer to the
[Troubleshooting section](#troubleshooting) section.
![hello_running](https://user-images.githubusercontent.com/9357244/27337907-10d49518-55d4-11e7-9e4c-01fe569187a0.png)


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

![hello_migrate](https://user-images.githubusercontent.com/9357244/27337901-10bf2d54-55d4-11e7-88ce-ea299393e2d4.png)

- Select __`another_runtime`__ from the meny.
- The Print component will disappear from the Device Simulation window.

![hello_migrated](https://user-images.githubusercontent.com/9357244/27337904-10c35cb2-55d4-11e7-9a0b-764f6a16585d.png)

- The __Print__ actor has migrated to the new terminal and the prints can now
be seen there instead.

![hello_migrate_terminal](https://user-images.githubusercontent.com/9357244/27337902-10c1dab8-55d4-11e7-801e-6c0e02999443.png)


### Migrate back and forth
- Test to migrate the __Print__ actor back and forth between the runtimes.
- The other actors can be migrated in the same manner.
- Above the actors the runtime in which the actor currently resides is labeled,
in addition migration status is stated during migration.

![hello_runtime_label](https://user-images.githubusercontent.com/9357244/27337910-10ddc016-55d4-11e7-99d6-6f2b95b2541f.png)


