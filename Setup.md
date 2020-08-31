# Setup with Docker (Recommended)

1. Clone the repository:
~~~
git clone https://github.com/interaction-lab/HARMONI.git
cd HARMONI
~~~

Note: you will likely also want to clone Harmoni platform specific package here (e.g. HARMONI-PC)

2. Set up cloud services/keys (optional):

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

(If you are planning on using dialogflow or other google services) TBD.

Note: Secret keys and configurations are done locally and mounted to images through the Docker-Compose.yml files
    
3. In order to run with window forwarding on linux use:
~~~
xhost +local:
~~~

Note: For Windows you will need to set up docker with WSL2


4. Use docker compose to launch the complete system (will build if necessary, use --build to force) for developing:
~~~
docker-compose -f docker-compose-harmoni-dev.yml up
~~~

# Setup without docker

For now this is a WIP. We recommend installing with python3 from source, like [here](https://www.miguelalonsojr.com/blog/robotics/ros/python3/2019/08/20/ros-melodic-python-3-build.html)

We recommend extending the blacklist packages to include:
~~~
catkin config --init -DCMAKE_BUILD_TYPE=Release --blacklist rqt_rviz rviz_plugin_tutorials librviz_tutorial turtlesim cv_bridge rqt_image_view turtle_actionlib turtle_tf2 turtle_tf rviz rviz_python_tutorial python_orocos_kdl --install
~~~

We provide the script installation.sh to set up after ROS is installed.