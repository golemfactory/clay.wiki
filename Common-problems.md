# Installation and running

## Problems with building (Ubuntu):
* in case of error `EnvironmentError: Library "OpenEXR.so" not found` use `sudo cp $HOME/.virtualenvs/golem-env/lib/python2.7/site-packages/OpenEXR.so /usr/lib/`
Alternatively: copy OpenEXR.so from Golem package. 

* in case of error `EnvironmentError: Library "('_psutil_linux.x86_64-linux-gnu.so', '_psutil_linux.so', '/usr/local/lib/python2.7/dist-packages/psutil/_psutil_linux.so')" not found` probably you have psutil installed in `/usr/lib`. Simplest way to fix this is to create a symlink:
` sudo ln -s /usr/lib/python2.7/dist-packages/psutil /usr/local/lib/python2.7/dist-packages/psutil`
and then
`sudo ln -s /usr/local/lib/python2.7/dist-packages/psutil/_psutil_linux.x86_64-linux-gnu.so /usr/local/lib/python2.7/dist-packages/psutil/_psutil_posix.so`

* in case a compilation problem while running `setup.py develop`: `Building TaskCollector failed b'make: g++-5: Command not found\nmake: *** [Release/taskcollector] Error 127\n'`, you may consider creating a symlink to the non-suffixed binary: `sudo ln -s /usr/bin/g\+\+ /usr/bin/g\+\+-5`

## Problems with building (Windows):
* `Import error: Twisted requires zope.interface 3.6.0 or later: no module named zope.interface.` Uninstall `zope.interface` and install it with `easy_install zope.interface` without root/admin rights
* `ImportError: No system module 'pywintypes' (pywintypes27.dll)`. Download pywin32 [from this site](https://sourceforge.net/projects/pywin32/files/pywin32/Build%20220/) install and copy $PYTHON/Lib/site-packages/pywin32_system32/pywintypes27.dll into $PYTHON/Lib/site-packages/win32/
* `EnvironmentError: Library "libgcc_s_dw2-1.dll" not found` Download the package gcc-core-4.4.0-mingw32-dll.tar.gz [from here](https://sourceforge.net/projects/mingw/files/MinGW/Base/gcc/Version4/Previous%20Release%20gcc-4.4.0/). Copy required dll from the bin folder into your mingw bin folder.
* `ImportError: No module named win32api` type `python -m pip install --no-cache pypiwin32`
* `Bad magic number in` <- remove all the .pyc files `find . -name '*.pyc' -delete`
* `Enum has Int field` or something like that. Remove module `enum34`.

## Starting application
* `argparse.ArgumentError: argument --log-format: conflicting option string(s): --log-format `
Reinstalling py.test and its plugins (.eggs directory should also cleared).

# Rendering 

## Blender results
* Final image have magenta elements - it's probably a problem with missing textures. Check that you're using relative paths in your scene and that you have added all the required resources during task definition. 
