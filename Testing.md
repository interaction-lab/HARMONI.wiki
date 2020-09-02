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

| Service  |Type  | Definition  |  Default value |
|---|---|---|---|
| harmoni_tts  | string   | Text to synthesize  | My name is HARMONI  | 
| harmoni_bot  |string   |Input text for dialogue system   | Hey  |  
| harmoni_face  |string   |Json format which contains information about the face expression (i.e., visemes and facial AUs)  | "[{'start': 0.075,'time': 2, 'type': 'viseme', 'id': 'POSTALVEOLAR'},{'start': 0.006, 'time': 2,  'type': 'action', 'id': 'happy_face'}]"  |  
| harmoni_web  |string   |Json format which contains information about div element to display on the WebApp| "{'component_id':'container_1', 'set_content': 'null'}"|  
| harmoni_speaker  |string   |File path to reproduce | "/root/harmoni_catkin_ws/src/HARMONI/harmoni_actuators/harmoni_tts/temp_data/tts.wav"|  
| harmoni_stt  | string   | File path to trascribe  |"$(find harmoni_stt)/temp_data/test.wav"  | 

For _harmoni_sensors_, no input value is provided because when you test them (e.g., harmoni_microphone), you only start the service.


### Test integration package with HARMONI

TODO