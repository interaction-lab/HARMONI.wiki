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

## Developing in HARMONI
For configuring git in the harmoni_core docker container you should create `.gitconfig` as a file instead of a directory:
~~~
$ cd ~
$ umount ~/.gitconfig
$ rm -rf .gitconfig
$ cat .gitconfig
~~~
Then press Ctrl-X to exit the file created. Then you can config your github in the container:
~~~
$ git config --global user.email "$EMAIL"
$ git config --global user.name "$NAME"
~~~
Now you can start developing.
### HARMONI description
The HARMONI repo includes as many packages as the number of routers, and the number of harmoni services (hardware-independent services). In the first release, they are:
- Routers:
  - Actuator
  - Dialogue
  - Detector
  - Sensor
- Services:
  - Web
  - Text-to-Speech
  - Amazon Lex
  - Speech-to-Text
  - Face Detector
Besides these packages, there are also the common library and messages packages. Finally, the core of the HARMONI is the _harmoni_decision_ package, which contains the only file the user is required to edit if he/she wants to use the HARMONI tool with a customized configuration, or if he/she wants to add a new package: _harmoni_decision/config/configuration.yaml_.
This file is structured as follows:
~~~
$REPO:
 $PACKAGE_NAME: list($ID)
~~~

### Package Description
Every package is structured as follows:
``` bash
$NAME
    |__ config
       |__ configuration.yaml
    |__ launch
       |__ $NAME_service.launch
    |__ scripts
        |__ $NAME
            |__ $NAME_service.py
            |__ *.py
    |__ src
        |__ $NAME
            |__ *.py
    |__ CMakeLists.txt
    |__ package.xml
    |__ setup.py
```

### Edit existing package

### Create a new package
For creating a new package, go to the terminal of the repo where you want to create your package, and run:
~~~
catkin create pkg $NAME
~~~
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

## Test a package
For testing the packages you created or the one provided by the HARMONI team, you can easily do it following the instructions below. You can both test the single package and then test if is correctly integrated with the whole system
### Test single package
For testing a single package (a new one, or the HARMONI one) go to the terminal of your container (harmoni_core if you added a package in HARMONI repo or ros_$HARDWARE terminal if you want to test a package of HARMONI-$HARDWARE repo) and run:
1. For HARMONI repo:
~~~
$ roslaunch harmoni_$PACKAGE harmoni_$PACKAGE_service.launch test:=true
~~~
2. For ros_$HARDWARE:
~~~
$ roslaunch $HARDWARE_$PACKAGE $HARDWARE_$PACKAGE_service.launch test:=true
~~~
For example go to the harmoni_core terminal and command:
~~~
$ roslaunch harmoni_tts tts_service.launch test:=true
~~~
or go to the pc_services terminal and run:
~~~
$ roslaunch pc_speaker speaker_service.launch test:=true
~~~

###   Test integration package with HARMONI
TODO