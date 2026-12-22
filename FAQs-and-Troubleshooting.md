**I can't seem to download or run sportal due to my computer not trusting the executable! What do I do?**

> There are 2 parts to this, Google Chrome possibly blocking the download, and Microsoft Windows Defender blocking the execution of the application. With Chrome, you may receive a 'Suspicious download blocked' in the downloads menu.  
> ![Download Blocked](imgs/chromeBlocked01.png)  
> Click on the right pointing triangle, which will then allow you to download the suspicious file anyway.
> ![Download Anyway](imgs/chromeBlocked02.png)
>
> When it comes to Windows Defender, you need to 'unblock' the file so it can be executed on your machine. You can do this by going to the file properties.  
> ![File Properties](imgs/windowsBlocked01.png)  
> In the properties window, click the 'Unblock' toggle in the General tab under Security.  
> ![Unblock File](imgs/windowsBlocked02.png)  
> At this point, you should be able to run Sportal!  
> <br>  
> <br>

**Where do I find my Signed License Key?**

> Your signed license key can be retrieved from the `/api/v1/licenses/overview` endpoint. The full URL will be `http://tenantName.region.qlikcloud.com/api/v1/licenses/overview`.  
> <br>  
> <br>

**Where do I find my license number? I just have a Signed License Key!**

> The signed license key (SLK) is actually just a JSON Web Token which has the license number (in format `0000 0000 0000 0000`) embedded in it. To get your license number FROM your SLK, you can decode it on your machine or reference it via [http://rd-supweb01.rdlund.qliktech.com:3000/](http://rd-supweb01.rdlund.qliktech.com:3000/).  
> <br>  
> <br>

**I'm using Sportal in a workshop, is there anything I need to consider?**

> Yes! The recommendation is to have it running on a single box, and send out the URL for that box for people to access Sporta. Note you'll have to add the URL to the `Web Integration` on the Qlik Tenant (this is a manual step).

##### IMPORTANT:

_After configuration, you can run sportal with the command line argument_ `--hidesettings` _to hide the setting icon. This way users cannot change the Sportal configuration._
