## Test a package

For testing the packages you created or the one provided by the HARMONI team, you can easily do it following the instructions below. You can both test the single package and then test if is correctly integrated with the whole system
### Test single package

For testing a single package (a new one, or the HARMONI one) go to the terminal of your container (harmoni_core if you added a package in HARMONI repo or ros_$HARDWARE terminal if you want to test a package of HARMONI-$HARDWARE repo) and run:

For HARMONI repo:
~~~
$ roslaunch harmoni_$PACKAGE harmoni_$PACKAGE_service.launch test:=true
~~~
For ros_$HARDWARE:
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
### Test integration package with HARMONI

TODO