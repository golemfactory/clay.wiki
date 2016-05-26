# About LuxRender
From LuxRender [website](http://www.luxrender.net/):

> LuxRender is a physically based and unbiased rendering engine. Based on state of the art algorithms, LuxRender simulates the flow of light according to physical equations, thus producing realistic images of photographic quality.

Golem allows users to compute their .lux scenes using LuxRender standalone.

# Splitting into subtasks

Luxrender task in Golem works diffrently then other renderers. Instead of rendering part of the image, whole image is rendered but with a lower quality. User may define subtask quality by specifing number of samples per pixel or defining how long should rendering take. 

# Collecting results


