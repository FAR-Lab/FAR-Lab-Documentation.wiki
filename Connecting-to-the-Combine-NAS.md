Within the lab, we have a Networked Attached Server (NAS). This allows you to store large files for all your projects. We have 96TB of storage on our NAS called Combine. Combine is backed up on it's twin, Silo. It is a secure and redundant place to store all research data.

1. The NAS is only accessible on a Conell VPN. You can connect to the proper VPN here: **ADD VPN directions**

2. The NAS has a Gigabit Ethernet connection in our lab. At best you will get 100MB/s transfer speeds. These are usually only achievable when you are physically in CDR and connected to Ethernet. I recommend using Ethernet for most NAS work.

3. You can connect to the NAS using SMB (SAMBA):

SAMBA - windows file sharing for both Mac and Windows
This is the preferred way to connect to the NAS. For ClifNAS, it is only accessible inside of CDR. 

On a Mac, use Finder and go to "Go --> Connect to Server" then use **smb://nascar.stanford.edu** or **smb://clifnas.stanford.edu**. 

On Windows use **\\nascar.stanford.edu** or **\\clifnas.stanford.edu** in the Windows explorer bar.

4. Remember your passwords. The only way to reset passwords is to email me and have me reset it. I am looking into a way to reset your own passwords now, but for the time being, please remember your passwords!

5. Don’t use spaces in file names. This can cause problems later on when trying to access files programmatically. Do this: “DriverCam”, Not this: “Driver Cam"

6. Give descriptive names to your file folders. This makes it easier to find things later. For example, with all the GoPro data, I recommend a file structure of “DriverCam”, “RoadCam”, “OBDData”