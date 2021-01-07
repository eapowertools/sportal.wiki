## Getting Sportal Running

1) The first thing you will want to do when getting started with sportal, is to download the latest sportal.exe from the [releases](https://github.com/eapowertools/sportal/releases/latest) page.  
*note that the .exe is a x64 build for Microsoft Windows operating systems. Sportal IS built using a cross platform compilier so please reach out to me if you'd like a release for another operating system.*  

2) Once sportal.exe is downloaded, you can double click the executable to lauch the application. A window should appear with some text, and at that point you can open a web browser and navigate to `http://localhost:8080`.  
*note: if you already have an application running on port 8080, or would like to specify a different port, see [Change Listening Port](https://github.com/eapowertools/sportal/wiki/Change-Listening-Port) on the right.*  

## Setting up Sportal for a tenant  

1) Before you configure sportal, you will first need to make sure JWT authentication is enabled on your tenant. This can be done by reaching out to Jeffrey Goldberg with your license key.  

2) The `Enable creation of groups` setting also needs to be toggled on in your tenant. This can be found in the Management Console under `Configuration -> Settings`  
![Enable creation of groups](imgs/groupsSetting.png)  

3) 