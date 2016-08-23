## Starting application

* `argparse.ArgumentError: argument --log-format: conflicting option string(s): --log-format `
[Solution](https://github.com/imapp-pl/golem/issues/113)

## Errors while testing tasks

* `Error 246/247` return as a result of task test - this usually means that memory limit is too low. To fix it go to provider tab, increase maximum memory limit and click "change". Wait a few minutes and then try again. 

## Problems with building (Ubuntu):
* in case of error `EnvironmentError: Library "OpenEXR.so" not found` use
`sudo cp $HOME/.virtualenvs/golem-env/lib/python2.7/site-packages/OpenEXR.so /usr/lib/`
* in case of error `EnvironmentError: Library "('_psutil_linux.x86_64-linux-gnu.so', '_psutil_linux.so', '/usr/local/lib/python2.7/dist-packages/psutil/_psutil_linux.so')" not found` probably you kave psutil installed in `/usr/lib`. Simplest way to fix this is to create a symlink:
` sudo ln -s /usr/lib/python2.7/dist-packages/psutil /usr/local/lib/python2.7/dist-packages/psutil`
and then
`sudo ln -s /usr/local/lib/python2.7/dist-packages/psutil/_psutil_linux.x86_64-linux-gnu.so /usr/local/lib/python2.7/dist-packages/psutil/_psutil_posix.so`

## Problems with building (Windows):
* in case of error `Import error: Twisted requires zope.interface 3.6.0 or later: no module named zope.interface.` Uninstall `zope.interface` and install it with `easy_install zope.interface` without root/admin rights
* in case of error `ImportError: No system module 'pywintypes' (pywintypes27.dll)`. Download pywin32 [this site](https://sourceforge.net/projects/pywin32/files/pywin32/Build%20220/) install and copy $PYTHON/Lib/site-packages/pywin32_system32/pywintypes27.dll into $PYTHON/Lib/site-packages/win32/