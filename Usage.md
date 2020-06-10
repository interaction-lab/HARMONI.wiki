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
Four terminals (1 for each repository, and 1 for each detector) will be open up:
1. harmoni_core (the ROS master)
2. ros_pc (PC services)
3. ros_w2l (Words-to-Letter for the speech-to-text detector)
4. harmoni_visual_detector (face detector)


## Run HARMONI
 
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
3. If you want to launch harmoni services only:
~~~
$ rlharmoniservices
~~~

After launching the ROS master, you can also launch the other services. For instance, go to the ros_pc terminal and launch all the pc service with the following command:
~~~
$ rlpcservices
~~~
After launching the ROS master, you can also launch the other detectors. For instance, go to the w2l terminal and launch speech-to-text detector with the following command:
~~~
$ rlspeech
~~~
or launch the face detector in the harmoni_visual_detector terminal
~~~
$ rlfacedetect
~~~
Now everything is setup for testing.
Once all the packages have been started up, you can run the pattern by running in the harmoni_core:
~~~
$ roslaunch harmoni_pattern dialoging_pattern.launch
~~~

## Run Package
If you want to run a single package, you can directly launch the node from the command line.

### Run a Service
If it is an HARMONI service (except for detectors), you can run it in the _harmoni_core_ container:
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