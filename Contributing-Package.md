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
Remember to push your contribution with git commands.

### Edit existing package
If you want to edit a package in HARMONI, you can do it in the _harmoni_core_ container. The default path is the HARMONI repo. If you want to start coding the VisualStudio run:
~~~
code
~~~
Edit the package you want, and then commit your changes. 
If you want to edit a package in HARMONI-$HARDWARE, you can do it in the _ros_$HARDWARE_ container.

### Create a new package
For creating a new package, go to the terminal of the repo where you want to create your package, and run:
~~~
catkin create pkg $NAME
~~~