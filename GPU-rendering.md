In general, all renderers supported by Blender can be used with GPU to some degree. All of them support [OpenCL](https://en.wikipedia.org/wiki/OpenCL) and a few additionally support [CUDA](https://en.wikipedia.org/wiki/CUDA).

## Renderers

### Natively supported renderers

* [Cycles](https://www.blender.org/manual/fr/render/cycles/index.html)
  * Default Blender renderer.
  * Supports both CUDA and OpenCL but with some [limitations](https://www.blender.org/manual/fr/render/cycles/gpu_rendering.html) related to limited GPU resources.
* [LuxRender](http://www.luxrender.net/)
  * An official Blender renderer. According to [this page](http://www.luxrender.net/wiki/GPU) it supports GPU rendering using both OpenCL and CUDA, but native implementation offers this feature only as so called hybrid rendering where CPU and GPU computations are mixed.
  * Pure GPU computations are very limited because the whole scene must fit into the GPU memory and is accessible only in development version of the [renderer](http://www.luxrender.net/wiki/GPU#Pure_GPU_Rendering_.28development_versions.29)
  * Description of [GPU Blender configuration](http://www.luxrender.net/wiki/GPU_in_blender)

### Unofficial add-ons

* [Maxwell](http://www.maxwellrender.com/)
  * An unbiased 3D render engine.
* [Mitsuba](http://www.mitsuba-renderer.org/)
  * Mitsuba is a research-oriented rendering system in the style of PBRT, from which it derives much inspiration. It is written in portable C++, implements unbiased as well as biased techniques, and contains heavy optimizations targeted towards current CPU architectures.

### Separate Blender build
* [OctaneRender](https://home.otoy.com/render/octane-render/)
  * The world’s first and fastest GPU-accelerated, unbiased, physically correct renderer. 
* [V-Ray](http://www.chaosgroup.com/en/2/vray_blender.html)
  * V-Ray for Blender is a project of V-Ray integration to Blender combining V-Ray’s flexibility and unprecedented speed with one of the world's most famous open source 3D applications.
  * [Setting up](http://docs.chaosgroup.com/display/VRAY3MAX/Set+Up+V-Ray+RT+GPU)