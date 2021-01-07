## Prerequisite  
- JWT authentication must be enabled on your tenant, reach out to Jeffrey Goldberg with your license key if this is not done  
- `Enable creation of groups` setting needs to be toggled on in your tenant. This can be found in the Management Console under `Configuration -> Settings`  
![Enable creation of groups](imgs/groupsSetting.png)  

## Getting Sportal Running  

1) The first thing you will want to do when getting started with sportal, is to download the latest sportal.exe from the [releases](https://github.com/eapowertools/sportal/releases/latest) page.  
*note that the .exe is a x64 build for Microsoft Windows operating systems. Sportal IS built using a cross platform compilier so please reach out to me if you'd like a release for another operating system.*  

2) Once sportal.exe is downloaded, you can double click the executable to lauch the application. A window should appear with some text, and at that point you can open a web browser and navigate to `http://localhost:8080`.  
*note: if you already have an application running on port 8080, or would like to specify a different port, see [Change Listening Port](https://github.com/eapowertools/sportal/wiki/Change-Listening-Port) on the right.*  

## Setting up Sportal for a tenant  

1) The first thing do once Sportal is running is to click on the setting icon on the bottom right of the screen, the setting pane should appear.  
![Empty Settings Pane](imgs/emptySettingsPane.png)  

2) Moving over to the management console in your tenant, goto the `Integration -> Web` page and create a new web integration. You can put any value as the name, but you must put the sportal URL as an origin. By default, this is `http://localhost:8080`, it will only change if you have changed the listening port.  
![Web Integration](imgs/webIntegration.png)  

3) After adding the origin and clicking create, a new web integration will appear, you can copy the ID by clicking the 3 horizontal dots on the right, and selecting `Copy ID`.  
![Copy ID](imgs/copyID.png)  

4)