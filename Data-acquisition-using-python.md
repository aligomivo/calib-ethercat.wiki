## Overview

To process data sends from the IMU over EtherCAT we have to acquire data, and to do that in a python script we use the `subprocess` library to communicate with the EtherCAT master using the commands line that we have seen in the [EtherCAT master wiki](https://gitlab.local.wandercraft.eu/ali/CalibrationIMU/wikis/setup-ethercat-master). This manual gives brief description on the different libraries used, and present the calibration method applied.

## Libraries

In order to communicate with the slave, and get the data, plot them and set a GUI, the use of some libraries is necessary, I put a brief description for each one with the used functions.
  
### Subprocess

Subprocess allow communication to the shell commands from our Python script, and should be used for accessing system commands. lately subprocess intends to replace several other, older modules and functions,like: os.system, os.spawn*, os.popen*, popen2.* commands.

##### Subprocess call()

Subprocess has a method call() which can be used to start a program or a command . The parameter is a list of which the first argument must be the program/command name.
here is an example on how to get the list of sdos in the slave:

```python
subprocess.call("ethercat sdos", shell=True)
```

>this method just run the command and it return nothing

to get the output of the command and save it, we can use a method called :

##### subprocess.check_output()

here is an example to get the value of the x acceleration axis and store it in a variable:

```python
Accel_x = subprocess.check_output("ethercat upload -t float 0x6000 1", shell=True)
```

### Animation

In order to plot live graph we have to import Animation classes from matplotlib

```python
import matplotlib.animation as animation
```
then we have to define a function that will contain live data ( which change over time) and we call it in the FuncAnimation() method that call our function every x ms ( x can be chosen by modifying the interval parameter in the method parameters) like the example below with animate is the function that contain live data and fig is the figure that we want to plot in our data:

```python
ani = animation.FuncAnimation(fig, animate, interval=1)
```
and we can save the animation to disk using [Animation.save](https://matplotlib.org/api/_as_gen/matplotlib.animation.Animation.html#matplotlib.animation.Animation.save)

### Tkinter

Tkinter is the standard GUI library for Python, it provides a fast and easy way to create GUI applications.

Creating a GUI application using Tkinter is an easy task. All you need to do is to: 

Import the Tkinter module.
```python
import Tkinter as tk
```
And create the GUI application main window. Then add one or more  widgets to the GUI application.
[link to the full code]

there are some images of the GUI for the IMU calibration

![start_page_gui](/uploads/bc920bea997cd71d0d5bb9d9011b7707/start_page_gui.png)

![calibration_frame](/uploads/d93a7304af664719405975f24741fe52/calibration_frame.png)

![pelvis_frame](/uploads/ddedb245bed82cf6c31f0cb269960b5b/pelvis_frame.png)




