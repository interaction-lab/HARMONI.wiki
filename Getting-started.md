# Setup with docker (recommended)

1. Create a directory for Harmoni to live in:
~~~
mkdir src && cd src
~~~

2. Clone the repository:
~~~
git clone https://github.com/interaction-lab/HARMONI.git
cd HARMONI
~~~

Note: you will likely also want to clone Harmoni platform specific package here (e.g. HARMONI-PC)

3. Set up AWS account following these steps: 

    Create an Amazon Web Services account. AWS has a 1 year free trial that includes a limited number of Polly usages.
    Keep this in mind so you do not get charged money at the end of the year.

    Once you've created an account, create an IAM user to access Polly.

      * Give the IAM user access permissions to AWS Polly.
      * Give the IAM user access keys. Be sure to save the secret key as you only have one chance to look at it.
      
    https://docs.aws.amazon.com/cli/latest/userguide/install-linux.html - Use this link to install the AWS CLI on your PC.
    
    Then, in the terminal,
    ~~~~
    $ sudo apt-get install awscli
    $ aws --version
    $ aws configure
    # Enter the IAM user access and secret keys here.
    ~~~~
    
4. In order to run with window forwarding on linux use:
~~~
xhost +local:
~~~

Note: For Windows you will need to set up docker with WSL2, and port forwarding using

5. Use docker compose to launch the complete system (will build if necessary, use --build to force) for developing:
~~~
docker-compose -f docker-compose-harmoni-dev.yml up
~~~

# Setup without docker


1. Install Ubuntu 16.04 on your computer

    http://releases.ubuntu.com/16.04/

2. Install ROS kinetic (full version)

    http://wiki.ros.org/kinetic/Installation/Ubuntu

3. Install Prerequisites
    ~~~~
    $ sudo apt-get install nodejs
    $ sudo apt-get install npm
    $ sudo npm install http-server -g
    $ ln -s /usr/bin/nodejs /usr/bin/node
    $ sudo apt-get install python-catkin-tools ros-kinetic-rosbridge-server portaudio19-dev vorbis-tools python3-scipy python3-numpy python3-empy python3-soundfile ffmpeg python3-opencv python3-pyaudio 
    ~~~~

4. Set up ROS with Python3:
    - Basic setup: execute the scripts with the shebang:
       ~~~~
       #!/usr/bin/env python3
       ~~~~
        If you get an error about some missing yaml library run in a terminal the following commands:
        ~~~~
        $ sudo apt-get install python3-pip python3-yaml
        $ sudo pip3 install rospkg catkin_pkg
        ~~~~
    - For additional setup, follow the instructions reported here:
        https://medium.com/@beta_b0t/how-to-setup-ros-with-python-3-44a69ca36674


5. Set up AWS account following these steps: 

    Create an Amazon Web Services account. AWS has a 1 year free trial that includes a limited number of Polly usages.
    Keep this in mind so you do not get charged money at the end of the year.

    Once you've created an account, create an IAM user to access Polly.

      * Give the IAM user access permissions to AWS Polly.
      * Give the IAM user access keys. Be sure to save the secret key as you only have one chance to look at it.
      
    https://docs.aws.amazon.com/cli/latest/userguide/install-linux.html - Use this link to install the AWS CLI on your PC.
    
    Then, in the terminal,
    ~~~~
    $ sudo apt-get install awscli
    $ aws --version
    $ aws configure
    # Enter the IAM user access and secret keys here.
    ~~~~

6. Clone the repository in <your_catkin_workspace>/src

    ~~~~
    $ git clone https://github.com/interaction-lab/HARMONI.git 
    $ git clone https://github.com/interaction-lab/HARMONI-PC.git (if you want to use the pc packages)
    ~~~~

7. Install packages:
    ~~~~
    $ sudo apt-get install ros-kinetic-audio-common-msgs
    ~~~~

8. Make everything:

    ~~~~
    $ cd ..
    $ catkin init 
    $ catkin config -DPYTHON_EXECUTABLE:=/usr/bin/python3
    $ catkin build 
    ~~~~