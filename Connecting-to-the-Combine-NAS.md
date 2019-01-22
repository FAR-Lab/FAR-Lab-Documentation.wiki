Within the lab, we have a Networked Attached Server (NAS). This allows you to store large files for all your projects. We have 96TB of storage on our NAS called Combine. Combine is backed up on it's twin, Silo. It is a secure and redundant place to store all research data.

1. The NAS is only accessible on a Conell VPN. You can connect to the proper VPN here: https://it.cornell.edu/cuvpn

2. When you connect to VPN make sure to add *@ct-vpn-acad* to your username (Ex: nm537@ct-vpn-acad)

2. The NAS has a Gigabit Ethernet connection in our lab. At best you will get 100MB/s transfer speeds. These are usually only achievable when you are physically in CDR and connected to Ethernet. We recommend using Ethernet for most NAS work.

3. You can connect to the NAS using SMB (SAMBA):

* On a **Mac**, use Finder and go to "Go --> Connect to Server" then connect to "smb://combine". 

* On **Windows** use "\\\\combine" in the Windows Explorer bar.

4. Remember your passwords. The only way to reset passwords is to email David or Wendy and have them reset it.

5. Don’t use spaces in file names. This can cause problems later on when trying to access files programmatically. Do this: “DriverCam”, Not this: “Driver Cam"

6. Give descriptive names to your file folders. This makes it easier to find things later. For example, directory names like “DriverCam”, “RoadCam”, “OBDData”