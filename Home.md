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
6)	Disabled all unused NICs on all physical servers – to avoid advisoryHostFQDNs.
 
