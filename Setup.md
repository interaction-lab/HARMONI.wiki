
# Setup with Docker (Recommended)

1. Clone the repository:
   ~~~
   cd ~
   mkdir catkin_ws
   cd catkin_ws
   mkdir src
   cd src
   git clone https://github.com/interaction-lab/HARMONI.git
   cd HARMONI
   ~~~

2. Only if you haven't already done it, set up cloud services/keys (optional):

    (If you are planning to use Lex or Polly) Set up AWS account following these steps: 

    Create an Amazon Web Services account. AWS has a 1 year free trial that includes a limited number of Polly usages.
    Keep this in mind so you do not get charged money at the end of the year.

    Once you've created an account, create an IAM user to access Polly and/or Lex.

      * Give the IAM user access permissions to AWS Polly and/or Lex.
      * Give the IAM user access keys. Be sure to save the secret key as you only have one chance to look at it.
      
    https://docs.aws.amazon.com/cli/latest/userguide/install-linux.html - Use this link to install the AWS CLI on your PC.
    
    Then, in the terminal,
    ~~~~
    $ sudo apt-get install awscli
    $ aws --version
    $ aws configure
    # Enter the IAM user access and secret keys here.
    ~~~~

    (If you are planning on using dialogflow or other google services)   
    You need to update private-keys.json in ./dockerfiles/config/ with your google credentials.
    When you activate google account API, you can create credentials for connecting HARMONI with your account, following this instraction.
    Get the API key (https://developers.google.com/maps/documentation/maps-static/get-api-key)
    You must have at least one API key associated with your project.

    To get an API key:

    * Go to the Google Cloud Platform Console.
    * Click the project drop-down and select or create the project for which you want to add an API key.
    * Click the menu button and select APIs & Services > Credentials.
    * On the Credentials page, click + Create Credentials > Create ID client OAuth.
    * Click Service Account, fill the input text with your name. Set the role to Editor, and click end.
    * Click the menu button and select APIs & Services > Credentials. In the Service Account table (at the bottom of the page) the account you just created will be displayed. Click on edit. Click on add new keys, and save it.
    * Click Close.
    * The new API key is listed on the Credentials page under API Keys.
    (Remember to restrict the API key before using it in production.)
    * Save private-keys.json

    Set credentials on HARMONI:

    ~~~~
    $ cd ~/catkin_ws/src/HARMONI/dockerfiles/config/
    $ nano private-keys.json
    # Copy and paste the json content generated in the previous steps.
    ~~~~

    Note: Secret keys and configurations are done locally and mounted to images through the Docker-Compose.yml files

3. Setup audio:
    Check which is your default card sound running: `aplay -l`
    ~~~~
    $ cd ~/catkin_ws/src/HARMONI/dockerfiles/config/
    $ nano .asoundrc
    # Update the hardware and soundcard id.
    ~~~~
    The speaker device is configured in the dockerfiles/config/.asoundrc file, whose contents are shown below:
    
    ~~~~
    pcm.!default {
      type plug
      slave {
        pcm "hw:0,0"
      }
    }
    ctl.!default {
      type hw
       card 0
    }
    ~~~~
     
    The speaker device is controlled by the hw values, currently listed as 0,0 (the card 0 should be the same number of the first number in hw:"0,0"). 
    To choose a speaker you may need to use the command `aplay -l `  to see what devices are available.
    

4. In order to run with window forwarding on linux use:
   ~~~
   cd ~/catkin_ws/src/HARMONI
   xhost +local:
   ~~~

   Note: For Windows you will need to set up docker with WSL2


5. Use docker compose to launch the complete system **full** (will build if necessary, use --build to force):
   ~~~
   docker-compose -f docker-compose-full.yml up
   ~~~ 
   If the terminal prints: "Hello, rosmaster", you successfully setup the HARMONI full container.

6. Open a new terminal. To get into this container, you will need to run the following to mount a terminal into the container:
   ~~~
   docker exec -it harmoni_full bash
   ~~~ 
   If this is successful, you will see:
   ~~~
   Hello! Welcome to Harmoni
   11:47 AM [develop] ~/harmoni_catkin_ws/src/HARMONI :
   root@harmoni_full# 
   ~~~ 
   From this point you may launch `roscore` or any other ros or harmoni command. 
   You will need to do this for every process you wish to run in the container.
   If the `roscore` run is successful, you will see:
   ~~~
   started core service [/rosout]
   ~~~

# Setup harmoni_core without docker

Prerequisites: ROS Kinetic, Melodic, or Noetic Installed

1. Clone the repository:
   ```bash
   mkdir -p catkin_ws/src
   cd catkin_ws/src
   git clone https://github.com/interaction-lab/HARMONI.git
   cd ..
   ```
2. install dependencies:
   ```bash
   sudo apt-get install ros-$ROS_DISTRO-audio-common
   ```


3. Build harmoni core packages:
   ```bash
   catkin build harmoni_common_lib harmoni_common_msgs harmoni_decision harmoni_pattern harmoni_recorder
   ```
   If you do not have catkin tools installed, follow this instruction (https://catkin-tools.readthedocs.io/en/latest/installing.html) or also install from pip running:
   
   ```bash
   pip3 install --user git+https://github.com/catkin/catkin_tools.git
   ```


# TODO
For now this is a WIP. We recommend installing with python3 from source, like [here](https://www.miguelalonsojr.com/blog/robotics/ros/python3/2019/08/20/ros-melodic-python-3-build.html)

We recommend extending the blacklist packages to include:
~~~
catkin config --init -DCMAKE_BUILD_TYPE=Release --blacklist rqt_rviz rviz_plugin_tutorials librviz_tutorial turtlesim cv_bridge rqt_image_view turtle_actionlib turtle_tf2 turtle_tf rviz rviz_python_tutorial python_orocos_kdl --install
~~~

We provide the script installation.sh to set up after ROS is installed.