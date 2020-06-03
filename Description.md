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
| Parameters           | Definition | Values |
|----------------------|------------|--------|
|user_id               |            |        |
#### Harmoni Speech-to-Text
Note: Run get_w2l_models.sh before attempting to launch this service.
| Parameters           | Definition | Values |
|----------------------|------------|--------|
|model_path               |            |        |
|w2l_bin              |            |        |
|subscriber_id             |            |        |

#### Harmoni Amazon Lex
| Parameters           | Definition | Values |
|----------------------|------------|--------|
|user_id               |            |        |
|bot_name              |            |        |
|bot_alias             |            |        |
|region_name           |            |        |


#### Harmoni Text-to-Speech
| Parameters           | Definition | Values |
|----------------------|------------|--------|
|region_name               |            |        |
|voice              |            |        |
|language             |            |        |
|outdir           |            |        |
|wav_header_length| ||
#### Harmoni Face Detector
| Parameters           | Definition | Values |
|----------------------|------------|--------|
|rate_frame               |            |        |
|up_sampling              |            |        |
|subscriber_id             |            |        |

### PC Services
#### Pc Microphone
| Parameters           | Definition | Values |
|----------------------|------------|--------|
|chunk_size               |            |        |
|total_channels              |            |        |
|audio_format_width             |            |        |
|audio_rate               |            |        |
|silence_limit_seconds              |            |        |
|previous_audio_seconds             |            |        |
|total_silence_samples               |            |        |
|silence_threshold              |            |        |
|device_name             |            |        |
|loudest_sound_value             |            |        |
|set_threshold             |            |        |
#### Pc Camera
| Parameters           | Definition | Values |
|----------------------|------------|--------|
|input_device_index               |            |        |
|show              |            |        |
|video_format             |            |        |
|fps             |            |        |
#### Pc Face
| Parameters           | Definition | Values |
|----------------------|------------|--------|
|min_duration_viseme               |            |        |
|speed_viseme              |            |        |
|timer_interval             |            |        |
|shell_command             |            |        |
#### Pc Speaker
| Parameters           | Definition | Values |
|----------------------|------------|--------|
|chunk_size               |            |        |
|total_channels              |            |        |
|audio_rate             |            |        |
|device_name|||