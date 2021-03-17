![](https://img.itch.zone/aW1hZ2UvNzA4MDkzLzM5MTc2MzUucG5n/347x500/Q0Styq.png)

## Link

https://jon-castro.itch.io/csgo-style-fps-movement

## Description

This links to a Unity project file

The file includes code for movement, jumping, sliding, and camera smoothing.

This is meant to serve as a base or a learning piece for anyone who wants to implement smooth first person movement.

An older version of the Unity input system is used here, so this may need to be adjusted to use the new system

## Post Mortem

The implementation here could be improved and there are still some bugs. 
First the camera smoothing could be much simpler.
The camera really just needs to Lerp to the position of the hitbox.
The movement could also be simplified by using the Character Controller on a base object, then moving the body and camera to follow the controller with a smoothing algorithm.