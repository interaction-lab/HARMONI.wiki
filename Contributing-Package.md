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

### Create a new package
For creating a new package, go to the terminal of the repo where you want to create your package, and run:
~~~
catkin create pkg $NAME
~~~