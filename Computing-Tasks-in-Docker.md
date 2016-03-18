# Computing Tasks in Docker

Various bits of information on the implementation of Docker-based tasks in Golem (a **Docker-based task** is a task that is computed in a Docker container).

## Overview of the implementation

Docker support is implemented by patching existing class hierarchy with a few Docker-specific fields and methods.



## How to prepare a Docker-based task

Right now the GUI does not support Docker-based tasks. The workflow for producing a Docker-based Blender task definition file is as follows:

1. Create and save a Blender task definition file in GUI. Suppose the file is `blendertask.gt`.
2. Run `scripts/pickle2json.py blendertask.gt blendertask.json` to convert the `.gt` file to JSON format.
3. Run `scripts/blender2docker.py blendertask.json docker-blendertask.json` to add Docker-specific data to the task definition file. This step does the following:
  * Adds the default Docker image `golem/blender` to the list of images required to compute the task.
  * Replaces the environment object with an instance of `BlenderDockerEnvironment`.
  * Changes the value of `main_program_file` from `<path-to-script-folder>/blendertask.py` `<path-to-script-folder>/docker_blendertask.py`.

The resulting file `docker-blendertask.json` may now be submitted for computation in Golem:

```
$ python gnr/node.py --task docker-blendertask.py
```
