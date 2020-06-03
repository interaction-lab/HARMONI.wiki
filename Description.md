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