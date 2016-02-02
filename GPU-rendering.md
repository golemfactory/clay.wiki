In general, all renderers supported by Blender can be used with GPU to some degree. All of them support OpenCL and a few additionally support CUDA.

## Renderers

### Natively supported renderers

* Cycles
* [LuxRender](http://www.luxrender.net/)
  * An official Blender renderer. According to [this page](http://www.luxrender.net/wiki/GPU) supports GPU rendering using both OpenCL and CUDA, but native implementation offers this feature only as so called hybrid rendering where CPU and GPGPU computations are mixed.
  * Pure GPU computations are limited because the whole scene must fit into the GPU memory 


### Unofficial add-on

* Maxwell
* [Mitsuba](http://www.mitsuba-renderer.org/)

### Separate Blender build
* Octane
* V-Ray