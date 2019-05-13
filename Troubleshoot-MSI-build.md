Sure thing. Here is a short instruction that, I hope, could help you or your team.

First of all, you have to copy installer to the Windows VM – there is no way to debug it in Linux. For the MSI troubleshooting you’ll require the extended MSI log. To obtain it you should start the new command prompt window as administrator and execute the following command:
```
msiexec /i “c:\temp\myinstaller.msi” /l*vx “c:\temp\install.log”
```
In the log file you will receive such errors:
```
MSI (s) (5C:1C) [22:31:50:250]: File: c:\Program Files\DebriefNG\p2\org.eclipse.equinox.p2.core\cache\binary\org.mwc.cmap.combined.feature_root_1.0.363; To be installed; Won't patch; No existing file
MSI (s) (5C:1C) [22:31:50:250]: Source for file 'filC127A50A0F02113F6AB7F2E2434033EE' is compressed
MSI (s) (5C:1C) [22:31:50:266]: Note: 1: 1335 2: Debrief.cab
MSI (s) (5C:1C) [22:31:50:422]: Note: 1: 1335 2: Debrief.cab
MSI (s) (5C:1C) [22:31:50:563]: Note: 1: 1335 2: Debrief.cab
MSI (s) (5C:1C) [22:31:50:719]: Note: 1: 1335 2: Debrief.cab
MSI (s) (5C:1C) [22:31:50:860]: Note: 1: 1335 2: Debrief.cab
MSI (s) (5C:1C) [22:31:51:000]: Note: 1: 1335 2: Debrief.cab
MSI (s) (5C:1C) [22:31:51:000]: Note: 1: 2262 2: Error 3: -2147287038
```
It means that this is the file that was not extracted. 

First, I thought that the file itself was corrupted but when I change the Wix config build order in the script, I receive errors of different files. When I temporary removed most of the plugins from the project in testing purposes I was able to build the working MSI with this file org.mwc.cmap.combined.feature_root_1.0.363. 

Then I realized that the problem was in sequence not in particular files. I decided to move several files from auto-harvesting to manual config. Installed > got error > searched log for the file > removed file from auto-harvesting > rebuild > installed and so on. At the end I got working solution with only 2 files in manual config.