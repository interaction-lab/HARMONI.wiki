# Use HARMONI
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
Four terminals (1 for the core, 1 for the platform, and 1 for each detector) will be open up:
1. harmoni_core (the ROS master)
2. ros_pc (PC services)
3. ros_w2l (Words-to-Letter for the speech-to-text detector)
4. harmoni_visual_detector (face detector)


## Run HARMONI
 
To begin working with ROS, we must start with roscore. The docker containers have been networked so we only need to invoke one core in one of the containers. In the harmoni_core terminal run:
~~~
$ roscore
~~~

> Harmoni is built on a hierarchical structure with four key pillars. They are sensing, detecting, acting, and the special case: dialoging. To separate the implementation of these four activities from high level control, we send information and commands to each of these pillars through what we call 'Routers'. Underneath the routers we implement 'Services' in which the specifics of the four pillars are spelled out (e.g. microphone sensing or face detection).

We provide a set of alias shortcuts for launching your project quickly and easily. The full list is defined in dockerfiles/config/setup_script.sh. We will show both the alias command and the full definition for clarity.

To start, you may like to launch the harmoni routers and/or services with different commands in the harmoni_core terminal:
1. If you want to launch both routers and harmoni services:
~~~
$ rlharmoni
alias rlharmoni="roslaunch harmoni_decision launcher.launch service:='harmoni'"
~~~
2. If you want to launch routers only:
~~~
$ rlrouter
alias rlrouter="roslaunch harmoni_decision launcher.launch service:=''"
~~~
3. If you want to launch harmoni services only:
~~~
$ rlharmoniservices
alias rlharmoniservices="roslaunch harmoni_decision launcher.launch router:=false service:='harmoni'"
~~~

> In harmoni we seek to provide a single point of truth for the configuration of the routers and services. Rather than generating multiple launch files for each configuration set, we use the python api for roslaunch to dynamically launch files based on the current configuration. We use launcher.launch to start the launcher.py node, which will start up the routers and services listed in the configuration.yaml file.


After launching the ROS master, you can also launch the other services. For instance, go to the ros_pc terminal and launch all the pc service with the following command:
~~~
$ rlpcservices
alias rlpcservices="roslaunch harmoni_decision launcher.launch router:=false service:='pc'"
~~~
After launching the ROS master, you can also launch the other detectors. For instance, go to the w2l terminal and launch speech-to-text detector with the following command:
~~~
$ rlspeech
alias rlspeech="roslaunch harmoni_stt stt_service.launch"
~~~
or launch the face detector in the harmoni_visual_detector terminal
~~~
$ rlfacedetect
alias rlfacedetect="roslaunch harmoni_face_detect face_detect_service.launch"
~~~
Now everything is setup for testing.
Once all the packages have been started up, you can run the pattern by running in the harmoni_core:
~~~
$ roslaunch harmoni_pattern dialoging_pattern.launch
~~~

## Run Package
If you want to run a single package, you can directly launch the node from the command line.

### Run a Service
If it is an HARMONI service (except for detectors, which are run in their own containers), you can run it in the _harmoni_core_ container:
~~~
roslaunch harmoni_$PACKAGE $PACKAGE_service.launch
~~~
For example:
~~~
roslaunch harmoni_tts tts_service.launch
~~~
This command allows you to verify if the package is correctly setup. If you want to test it, look at the "Running a test" Section.
If you want to run a detector, use the same command but in the corresponding container. For example, for the stt package, use the ros_w2l container for running the script.
If it is an HARMONI-$HARDWARE service (except for detectors), you can run it in the _ros_$HARDWARE_ container:
~~~
roslaunch $HARDWARE_$PACKAGE $PACKAGE_service.launch
~~~
For example:
~~~
roslaunch pc_microphone microphone_service.launch
~~~

Each launch file provides the user a set of arguments:
- test: bool (set it to true if you want to run a test, see Section "Running a test")
- input_test: string (set it according to the data that you want to input to the package)
- id_test: string (set it as the id you chose for the _configuration.yaml_ file setting in the harmoni_decision)

### Run a Router
For running a router you can run the following command:
~~~
roslaunch harmoni_$ROUTER $ROUTER.launch
~~~
For instance:
~~~
roslaunch harmoni_detector detector.launch
~~~