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

After receiving all parts of images they are paste together into final image / frames. Frames will be saved in the "output file" directory and will be named like output file with added frame numbers, ie. if user define output file to be 
`/home/golem/img/my_img.EXR` than the first frame will be saved in `/home/golem/img/my_img0001.EXR`, fourth in `/home/golem/img/my_img0004.EXR`, etc.


# Verification

User may choose simple verification, than correctness of computation is not checked (only image size and type is checked) or advance verification when a random small part of the image is rendered locally and compared with received result. This method is more secure but slower. 

# Task specific options guide

* Main scene file: click "..." button on the right to choose .blend file. If scene is using external resources, textures, etc. and they are not built into .blend file than you should add them using "Add"  button. Make sure that your scene is using only relative paths, otherwise your task won't compute properly. 

* Frames: if checkbox is not checked than only the first frame will be render. If you want to render specific frame or set of frames, check checkbox and write numbers of frames that should be rendered. You may use short notation, eg.: "1-4, 10-20;2" will render frames 1, 2, 3, 4, 10, 12, 14, 16, 18, 20. 