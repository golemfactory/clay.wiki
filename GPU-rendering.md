In general, all renderers supported by Blender can be used with GPU to some degree. All of them support [OpenCL](https://en.wikipedia.org/wiki/OpenCL) and a few additionally support [CUDA](https://en.wikipedia.org/wiki/CUDA).

## Renderers

### Natively supported renderers

* [Cycles](https://www.blender.org/manual/fr/render/cycles/index.html)
  * Default Blender renderer.
  * Supports both CUDA and OpenCL but with some [limitations](https://www.blender.org/manual/fr/render/cycles/gpu_rendering.html) related to limited GPU resources.
* [LuxRender](http://www.luxrender.net/)
  * An official Blender renderer. According to [this page](http://www.luxrender.net/wiki/GPU) it supports GPU rendering using both OpenCL and CUDA, but native implementation offers this feature only as so called hybrid rendering where CPU and GPU computations are mixed.
  * Pure GPU computations are very limited because the whole scene must fit into the GPU memory and is accessible only in development version of the [renderer](http://www.luxrender.net/wiki/GPU#Pure_GPU_Rendering_.28development_versions.29)
  * [GPU Blender configuration](http://www.luxrender.net/wiki/GPU_in_blender)

### Unofficial add-on

* [Maxwell](http://www.maxwellrender.com/)
* [Mitsuba](http://www.mitsuba-renderer.org/)

### Separate Blender build
* [OctaneRender](https://home.otoy.com/render/octane-render/) is the world’s first and fastest GPU-accelerated, unbiased, physically correct renderer. 
* [V-Ray](http://www.chaosgroup.com/en/2/vray_blender.html)
  * [Setting up](http://docs.chaosgroup.com/display/VRAY3MAX/Set+Up+V-Ray+RT+GPU)