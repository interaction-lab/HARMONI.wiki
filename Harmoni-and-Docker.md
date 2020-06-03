## Organization
The center of the Harmoni tool runs on a single core container, which is responsible for the following:

   - Central Control
        - Harmoni Decision Manager
        - Harmoni Knowledge Store (Possibly seperate out?)
        - Harmoni Behavior Patterns
    - Common
        - Harmoni Common Lib
        - Harmoni Common Messages
    - Routers
        - Dialogue
        - Detectors
        - Actuators
        - Sensors

Around that core exists an ecosystem of supporting children, which will live in their own containers and interface with hardware or with custom processes. These children are coupled with the harmoni core libaries to provide standard communication and control methods, making them easy to extend or replace.

    - Harmoni Dialogue (1 Container Active)

    - Harmoni Detectors (N Containers)

    - Harmoni [External] (1 Container in individual repo, e.g. Harmoni-PC)
## Docker Containers
We provide two sets of docker containers. The first set is a heavier development set of containers, which are based off of a ubuntu-16 image and contain graphical tools for use in a typical development cycle. These containers are built on top of one another and are named with their development purpose and the suffix -dev.

The second set of containers are for use in deployment or on machines with limited space. These are built on top of the OSRF distribution of ros-kinetic, and have been named according to what was included in the container.

All containers are built on Ros Kinetic with python 2.7, but with the catkin-workspace set up to default to python 3.6. In future releases we may build containers entirely without python2.7, including a ros installation that is built on python3.6. We may also choose to jump directly to Ros 2.
