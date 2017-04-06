# WorkInProgress

It helps to put extracted contents of this dir to shared folder of your virtual machine.
https://drive.google.com/drive/folders/0B0YJ4lLHU6wWX3lnQk1UMER3ME0?usp=sharing

1. Install python2.7 32bit (remember to check "Add python.exe to Path")
1. Install VirtualBox with python bindings
1. Install innosetup
1. Install VCforPython27
1. Install DockerToolbox
1. Restart OS
1. Run `cd %VBOX_MSI_INSTALL_PATH%\sdk\install` and `python vboxapisetup.py install` in administrator CMD (Start > "CMD" Ctr-Shift-Enter)
1. Verify that everything worked well by running (in CMD or PowerShell) `python -c "import vboxapi"`
1. Clone golem to `C:\golem`
1. `    cd C:\golem`
    `pip install -r requirements-winpackager.txt`
1. Add `C:\Python27\Lib\site-packages\PyQt5` to system PATH
1. Restart OS
1. Populate `golem\Installer\Installer_Win\deps`
1. Run `golem\Installer\Installer_Win\install_script.iss` in innosetup
1. `Build > Compile`. If you get `No files found matching "C:\golem\dist\"` try running `python setup.py pyinstaller` in golem dir.