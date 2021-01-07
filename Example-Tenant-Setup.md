### Pre-requisites before configuring your tenant assets and governance (see [Getting Started](https://github.com/eapowertools/sportal/wiki/Getting-Started))
* JWT enabled and configured
* Auto Group Creation enabled

## Summary
The end result of Sportal should allow you to click on a user, log in as that user, and see all of their content through the eyes of that user. To achieve  this, we need to make sure we have content created and organized!  

We will need:  
* **Apps**  - apps relevant to your use cases
* **Spaces** - access to these will be tied to the groups coming from Sportal  
* **Data Connections** - files and data connections that developers need
* **Links** - links to external resources/sites
* **Pinned Charts** - pin relevant charts for each user to fill out the landing page

## Spaces
Spaces are the mechanism that we will use to organize apps, links, and in some cases, data connections. Access and roles will be given to each space by using the group attributes from Sportal.  

### Example of a **Shared Space** being used to execute an analytics project  

![Shared Space](imgs/shared_space.png)  
In this example, we have a shared space with a single app currently being worked on. The **Marketing** group has view access to the Space. They can see the app, and theu can view the sheets that have been made public. They can also see the link to the Project SoW. Anyone with the group **Qlik Developer** or **External Consultant** can view the app, create sheets, and build applications in the space. They also have access to a Google BigQuery data connection, and a spreadsheet that has been uploaded to the space.  
<br>
<br>

### Example of a **Managed Space** being used to store Sales apps
![Managed Space](imgs/managed_space.png)  
In this example, we have a managed space dedicated to sales information. Anyone in the **Sales**, **Marketing**, or **Executive** groups can see all apps and links. **Sales** can also create their own sheets in the apps (if they have a Professional license) because they have been given the __contribute role__ in the space. Anyone in the **Qlik Developers** group can publish content, and manage access to the space.

<br> 

## Developer Workflow

Sportal can also be utilized to easily show the below developer workflow/application lifecycle in SaaS.  

![Developer Workflow](imgs/dev_workflow.png)

1. Use an IT Persona to create an app in Dev, and publish to Test.
2. Grant a business persona access to Test.
3. Use the business person to access the app.
4. Use an IT manager / developer persona to remove from Test, migrate the app to the Prod space, and then publish the app from Prod to the relevant managed space(s)

<br> 

## Scenarios

**Potential Personas**
* Executive
* Sales Director
* Sales Rep
* Financial Analyst
* Marketing
* Supply Chain
* Qlik COE Manager
* Qlik COE Developer (IT)
* External Consultant

**Spaces**

Shared Spaces
* Administration
* Dev
* Prod
* Marketing Consulting Project

Managed Spaces
* Executive
* Finance
* IT
* Marketing
* Sales
* Supply Chain
* Test

**Groups**

* Executive
* North
* South
* Sales
* Supply Chain
* Marketing
* Qlik Developer
* IT
* External

