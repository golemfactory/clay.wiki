# About Blender

From Blender [website](https://www.blender.org/)

> Blender is the free and open source 3D creation suite. It supports the entirety of the 3D pipeline—modeling, rigging, animation, simulation, rendering, compositing and motion tracking, even video editing and game creation. 

Golem is supporting rendering images and frames from .blend files using Blender. 

# Splitting into subtask

1) If there is only one image to render.
We're using "crop to window" mechanism to define only a part of a picture that current node should render.  

2) If there are as many frames as total tasks

Each frame is a different task. 

3) If there are more frames than total tasks

Each task contains a few frames.

4) If there are less frames than total tasks

Each task contains a part of one frame. 

# Collecting results



# Verification

