## About LuxRender
From LuxRender [website](http://www.luxrender.net/):

> LuxRender is a physically based and unbiased rendering engine. Based on state of the art algorithms, LuxRender simulates the flow of light according to physical equations, thus producing realistic images of photographic quality.

Golem allows users to compute their .lux scenes using LuxRender standalone.

## Splitting into subtasks

Luxrender task in Golem works diffrently then other renderers. Instead of rendering part of the image, whole image is rendered but with a lower quality. User may define subtask quality by specifing number of samples per pixel or defining how long should rendering take. 

## Collecting results

Luxrender standalone produces .flm files in which current render results are saved and can be continued or merged. Recieved .flm files are merged into final flm file which is used to generate final image. Rendering is indeterministic so the number of samples per pixel in subtasks adds up to the final number of samples per pixel in final image. 

## Verification

It's difficult to verify images from Luxrender because of their not deterministic. Therefore we cannot use metrics that compare pixel colors. `luxmerger` application however should return an error if flm file doesn't fit to others. 

## Task specific options 

* Main scene file: click "..." button on the right to choose .lxs file. If scene is using external resources, textures, etc. you should add them using "Add"  button. Make sure that your scene is using only relative paths, otherwise your task won't compute properly. If there is an .flm file with proper resolution in additional resources than rendering will be continued from this file. 

* Subtask stop condition: halt time means that each subtask will be stopped after specific number of seconds. Halt spp means that each subtask will be stopped after generating specific number of samples per pixel. Images will be added so if you want to generate image with 2000 samples per pixel you may split your task into 100 subtasks with halt spp equal 20 or into 20 subtask with halt spp equal 100. 
