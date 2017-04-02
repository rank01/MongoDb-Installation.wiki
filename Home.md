Welcome to the MongoDb Ops Manager -Installation wiki!


Step 1 ::

Prerequisites:: 
1)	Login to the servers with admin rights. 
2)	Make sure all physical servers have “interleaving enabled” to avoid performance problems. 
         http://frankdenneman.nl/2010/12/28/node-interleaving-enable-or-disable/
3) 	Make sure servers have drive letters below:
•	C: Operating system
•	D: MongoDB binary, ops manager binary, automation agent binary, monitoring agent binary and all the logfiles.
•	E: mongodb data files/logfiles
•	F: blockstore data file - applicable ONLY for ops manager server, used to do backup only 
4)	Disabled all unused NICs on all physical servers – to avoid advisoryHostFQDNs.
 


Step 2 ::

Install MongoDB Binary 3.4.2

Validate data disk block size

a)Format all SAN Data Drives (after D: ) to NTFS 64KB (cluster size).
 For drives housing snapshot folders,leave the 
  cluster size at 4KB (default) i.e. Snapshot = R:\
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
d)	Download  vcredist_x64.exe from http://originaldll.com/file/vcredist_x64.exe/36865.html

	Click “run as Administrator” on vcredist_x64.exe

Step 3::


Download mongod Enterprise:

https://www.mongodb.com/download-center#enterprise


Step 4::

Install mongodb-win32-x86_64-enterprise-windows-64-3.4.2    (For Ops manager AppDb)

 




1)	Click Run 
  
 



2)	Click Next
 

3)	Accept the agreement and Click Next.
 
4)	Click Custom
If you need to change the defaults like folder or drive, as done here or you can just pick the Complete and everything will be installed on the C-drive by default

  

5)	Click Browse.
 

6)	Change the folder name to D:\MongoDB\Server\3.4\
 
       Click OK

7)	Click Install
 
8)	Once completed, 

9)	Go to Advanced system settings -> System variable -> add D:\MongoDB\Server\3.4\bin in the PATH.
       
	From a admin  cmd prompt run the below  command

          SET PATH=%PATH%;D:\MongoDB\Server\3.4\bin


10)	Go to Dos command. Run “mongo –- version” to verify the mongo is installed successfully.
      
Expected result::

C:\Windows\system32>mongo --version

MongoDB shell version v3.4.2

git version: 3f76e40c105fc223b3e5aac3e20dcd026b83b38b

OpenSSL version: OpenSSL 1.0.1u-fips  22 Sep 2016

allocator: tcmalloc

modules: none

build environment:
    
    
    distmod: 2008plus-ssl

    distarch: x86_64

    target_arch: x86_64


Step 5::

Setup MongoDB App database (for ops manager)

1)	Create directory:

mkdir e:\mongodb_opsmanager\cfg\log

mkdir e:\mongodb_opsmanager\data\cluster\

2)	Create mongod.cfg file and store under e:\mongodb_opsmanager\cfg\

Mongod.cfg  :: The sample file


systemLog:

    destination: file

    path: e:\mongodb_opsmanager\cfg\log\mongod.log

storage:

    dbPath: e:\mongodb_opsmanager\data\cluster

    journal:

           enabled: true

    wiredTiger:

      engineConfig:

         cacheSizeGB: 8

net:

   port: 27017

replication:

    replSetName: prod_dcp_opsrs

security:

    keyFile: e:\mongodb_opsmanager\cfg\mongoKeyFile



 
 


 




 




 


 
