## HARMONI description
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
In addition, the HARMONI team provided additional hardware-dependent services for the pc in the HARMONI-PC repo. The services available are:
- Services:
  - Microphone
  - Camera
  - Face
  - Speaker

## Package Description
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
For setting the parameters of the different packages, the HARMONI team provided a configuration.yaml file, that could be changed according to the user setup requirements. In the following section, we describe the parameter for each package of HARMONI.
### HARMONI Services

#### Harmoni Web
#### Harmoni Speech-to-Text
#### Harmoni Amazon Lex
--------------------------------------
|Parameters| 	Definition |	Values|
--------------------------------------
|user_id |		| |
|bot_name |		||
|bot_alias| 		||
|region_name| 		||
#### Harmoni Speech-to-Text
#### Harmoni Face Detector

### PC Services
#### Pc Microphone
#### Pc Camera
#### Pc Face
#### Pc Speaker