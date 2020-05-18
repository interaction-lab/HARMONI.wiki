# Use HARMONI for developing
Open the folder:
~~~
$ cd ~/catkin_ws/src/HARMONI
~~~
In order to run with window forwarding on linux use:
~~~
$ xhost +local:
~~~
 Use docker compose to launch the complete system (will build if necessary, use --build to force) for developing:
~~~
$ docker-compose -f docker-compose-harmoni-dev.yml up
~~~
Three terminals will be open up:
1. harmoni_core (the ROS master)
2. ros_pc (PC services)
3. ros_w2l (Words-to-Letter for the speech-to-text detector)

In the harmoni_core terminal run:
~~~
$ roscore
~~~
Then you can launch the harmoni routers and/or services with different commands in the harmoni_core terminal:
1. If you want to launch both routers and harmoni services:
~~~
$ rlharmoni
~~~
2. If you want to launch routers only:
~~~
$ rlrouter
~~~
2. If you want to launch harmoni services only:
~~~
$ rlharmoniservices
~~~

After launching the ROS master, you can also launch the other services. For instance, go to the ros_pc terminal and launch all the pc service with the following command:
~~~
$ rlpcservices
~~~
 
# Create a package

##  Test single package

##  Test integration package with HARMONI