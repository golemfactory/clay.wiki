Symptoms
--------
**Environment:** Windows, using Hyper-V (not Docker Toolbox)

When adding a task this error message pops up:

[[/resources/mount_error.png]]

Logs:
```
2019-01-04 17:37:07 CRITICAL twisted                             Unhandled error in Deferred:
2019-01-04 17:37:07 CRITICAL twisted                             
Exception: 500 Server Error: Internal Server Error ("error while mounting volume '': VolumeDriver.Mount: exit status 255")
```

Possible causes
---------------

### 1. SMB Port unreachable

#### Diagnosis
This should be checked earlier when Golem is starting and reported in logs:
```
ERROR    [golem.docker.hypervisor.hyperv     ] Port 445 unreachable. Please check firewall settings.
```

To double check, [make sure the Golem VM is running](#how-to-make-sure-golem-vm-is-running) and type the following command in PowerShell:
```
docker-machine.exe --native-ssh ssh golem "if nc -z -w 1 $env:COMPUTERNAME 445 ; then echo OK ; else echo Error ; fi"
```
If the port is reachable the command output will say `OK`, otherwise it will say `Error`.  
If you're using cmd instead of PowerShell just replace `$env:COMPUTERNAME` with `%COMPUTERNAME%` in the command.

#### Solution
If you're using only the default Windows firewall (Windows Defender):
1. Go to Windows Defender settings in control panel.
1. Open "Advanced settings".
1. Click "Incoming rules".
1. Find "Golem SMB" rule on the list.
    * If it's not there => open PowerShell as administrator and run the following command:
    ```
    New-NetFirewallRule -DisplayName "Golem SMB" -Name "GOLEM-SMB" `
     -Direction Inbound -LocalPort 445 -Protocol TCP `
     -RemoteAddress 172.16.0.0/12 -LocalAddress 172.16.0.0/12 `
     -Program System -Action Allow
    ```
    * If it's there => check if it's enabled. If not just click "Enable" in the actions menu on the right.
1. You should be done! ✅ 

If you're using custom, third-party firewall: we won't help you. Find out how to open ports in your firewall's documentation. Port 445 should be open for incoming TCP connections from 172.16.0.0/12 subnetwork (don't worry, this is just virtual subnetwork for VMs, you're not opening your port to the world).

***

### 2. golem-docker user not present, or improperly configured
Open user management (`lusrmgr.msc` in terminal) and make sure there is a user named `golem-docker`.  
Then right-click the user name, choose "Properties" and make sure they look like this:

[[/resources/golem_docker_user.png]]

If the "Password never expires" checkbox isn't selected, check it and save. That should be it. ✅ 

***

### 3. Golem's "ComputerRes" directory not shared

Run `Get-SmbShare` in PowerShell. In the output there should be entries with Golem data directories:
```
...
C37A161EDD52B4F2C7C59E6144A47595 *         c:\users\golem\appdata\local\golem\golem\default\rinkeby\computerres
DDE5B5B8924D95D303468DB8048F07A9 *         c:\users\golem\appdata\local\golem\golem\default\mainnet\computerres
...
```
Note: *If you're not using the default Golem data directory paths could be different.*  
If you don't see anything like this in the output that means shares need to be created. Golem should do this automatically on startup. Just click "Yes" to allow it. ✅ 

[[/resources/allow_powershell.png]]

⚠️ In case the above dialog box doesn't appear, or despite clicking "Yes" shares are not created, please report to the Golem team for help.

***

### 4. Wrong permissions
1. Go to your Golem data directory.
1. Right-click "ComputerRes" folder and select "Properties".
1. Go to "Security" tab and click "Advanced" button.
1. Open "Permissions" tab and make sure "golem-docker" user has full control for subfolders and files:
    [[/resources/folder_permissions.png]]
1. Open "Share" tab and make sure "golem-docker" user has full control:
    [[/resources/share_permissions.png]]
1. You're done. ✅ 

***

### 5. Other causes
We are aware that there are more possible causes of mount errors than the ones listed above. However, they were not yet properly analyzed and mitigated. To obtain more diagnostic information ("exit status 255" isn't very informative, is it?) you can look into VM's kernel logs. In order to do that run the following command in terminal right after the error occurs (before just [make sure that the VM is still running](#how-to-make-sure-golem-vm-is-running)):
```
docker-machine --native-ssh ssh golem dmesg
```

***

### How to make sure Golem VM is running
There are numerous ways to do this. The easiest way to check if VM is ready is to run the following command in terminal:
```
docker-machine ls
```
There should be `golem` machine listed in the command's output with state `Running`:
```
NAME    ACTIVE   DRIVER       STATE     URL                        SWARM   DOCKER        ERRORS
golem   -        hyperv       Running   tcp://192.168.4.107:2376           v18.06.1-ce
```
If it's not running use this command to start it:
```
docker-machine --native-ssh start golem
```