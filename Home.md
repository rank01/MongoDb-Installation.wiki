Welcome to the MongoDb-Installation wiki!
Step 1 ::

Prerequisite 
1)	Login to the servers with admin rights. 
2)	Make sure all physical servers have “interleaving enabled” to avoid performance problems. 
         http://frankdenneman.nl/2010/12/28/node-interleaving-enable-or-disable/
3)	Make sure servers have drive letters below:
•	C: Operating system
•	D: MongoDB binary, ops manager binary, automation agent binary, monitoring agent binary and all the logfiles.
•	E: mongodb data files/logfiles
•	F: blockstore data file - applicable ONLY for ops manager server, used to do backup only 
4)	Disabled all unused NICs on all physical servers – to avoid advisoryHostFQDNs.
 
Step 2 ::

Install MongoDB Binary 3.4.2
Validate data disk block size
a)Format all SAN Data Drives (after D: ) to NTFS 64KB (cluster size). For drives housing snapshot folders,leave the cluster size at 4KB (default) i.e. Snapshot = R:\
b)	Click Start, Click Run, Type cmd in the Open box, and then press ENTER.
c)	At the command prompt, type 
       wmic volume get name, blocksize
         and then press ENTER.

	Expected results::

C:\WINDOWS\system32>wmic volume get name, blocksize
BlockSize  Name
4096       C:\
4096       D:\
65536      E:\
