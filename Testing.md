## Test a package

For testing the packages you created or the one provided by the HARMONI team, you can easily do it following the instructions below. You can both test the single package and then test if is correctly integrated with the whole system
### Test single package

For testing a single package (a new one, or the HARMONI one) go to the terminal of your container (harmoni_core if you added a package in HARMONI repo or ros_hardware terminal if you want to test a hardware package) and run:

~~~
$ roslaunch harmoni_$PACKAGE harmoni_$PACKAGE_service.launch test:=true
~~~

For example go to the harmoni_core terminal and command:
~~~
$ roslaunch harmoni_tts tts_service.launch test:=true
~~~
or go to the ros_hardware terminal and run:
~~~
$ roslaunch harmoni_speaker speaker_service.launch test:=true
~~~
When you set the arg _test_ to True, the service uses the default _test_input_ value.
For each package, here the default value provided by the Harmoni team:


### Test integration package with HARMONI

TODO