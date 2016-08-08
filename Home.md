## RAST

This package contains a jar file which checks the given code satisfies CERT coding standard. RAT is used to process a large number of source code written in java. It won't compile and generate the class file, it will only verify any coding standard violation is present or not. So input should be an error-free(completed successful compilation) java file.
 

##RAST installation

* Download the rast_package from GitHub and extract it. You can see one executable binary rast and one directory rasttool
* If the above two files are present go to the directory and type the following command to make it executable
```
sudo chmod a+x rast
```
* Move rasttool directory to /usr/lib/
```
mv rasttool/ /usr/lib/
```
* Move rast to bin folder
```
mv rast /bin/
```
* Now installation is done please restart the terminal and type rast -h you will get the man page


##RAST manual

Before starting the tool verify whether it is configured properly or not by typing rast -h in the terminal. If you are getting manpage properly then the configuration is proper.

```
rast -h
```

You will get the help page.

#####Batch Checking 


Batch Checking is useful to automate the scanning process. Assume you have 100+ files 

```
rast -b <DirName>
```

Give a valid Directory location of the source code. (Ex: /Samples)

It will generate a report of the coding violation present in the given directory. You can access the error log(errorlog.txt) which will be in the home folder.

 
#####Single file Checking

Single file Checking is useful when you are verifying at the coding time

```
rast -s <FileName>
```
The filename should end with .java
 

 