**Where do I find my Signed License Key?**  
> Your signed license key can be retrieved from the `/api/v1/licenses/overview` endpoint. The full URL will be `http://tenantName.region.qlikcloud.com/api/v1/licenses/overview`.  
<br>  
<br>  

**Where do I find my license number? I just have a Signed License Key!**  
> The signed license key (SLK) is actually just a JSON Web Token which has the license number (in format `0000 0000 0000 0000`) embedded in it. To get your license number FROM your SLK, you can decode it on your machine or reference it via [http://rd-supweb01.rdlund.qliktech.com:3000/](http://rd-supweb01.rdlund.qliktech.com:3000/).  
<br>  
<br>  
  
**I'm using Sportal in a workshop, is there anything I need to consider?**  
> Yes! The recommendation is to have it running on a single box, and send out the URL for that box for people to access Sporta. Note you'll have to add the URL to the `Web Integration` section in your tenant.  

##### IMPORTANT:  
_After configuration, run sportal with the command line argument_ `--hidesettings` _to hide the setting icon. This way users cannot change the Sportal configuration._  
