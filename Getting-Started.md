## Prerequisites

- A Qlik Tenant
- `Tenant Admin` role on the tenant
- JWT authentication must be enabled on your tenant, it should be enabled, but you might have to reach out to support if you are on an old tenant with this not enabled. If you are not sure how to find your license number, check out the [FAQ](https://github.com/eapowertools/sportal/wiki/Troubleshooting-FAQ)
- An API Key. Instructions can be found [here](https://qlik.dev/authenticate/api-key/generate-your-first-api-key/).
- `Creation of groups` setting must be enabled on the tenant. This can be found under `Settings` on the `Qlik Administration` page.  
  `Settings -> Feature control -> Creation of groups`  
  ![Enable creation of groups](imgs/groupsSetting.png)

## Getting Sportal Running

1. The first thing you will want to do when getting started with Sportal, is to download the latest sportal release from the [releases](https://github.com/eapowertools/sportal/releases/latest) page.
   - for Windows users download the `sportal.exe` file
   - for OsX users, download the `sportal` binary

_if you are looking for a release for another operating system, please reach out to the package owner_

2.  For both Windows and osX, simply just download the respective file, and double click on it to get it running. After that, open your browser of choice and navigate to `http://localhost:8080`. Below are operating specific instructions as well as if you want to run Sportal via the command line/terminal.

    #### Windows
    - The first time you run the application, you may get a Windows Defender popup - select `More Info -> Run Anyway`. You should not be prompted for this again.
    - To run sportal via command line, simply navigate to the folder where the executable resides and enter `sportal.exe` into the prompt.

    #### osX
    - To launch sportal on a Mac via the terminal, open a new terminal window and run `./sportal` in the folder the downloaded binary file resides in.

_if you already have an application running on port 8080, or would like to specify a different port, see [Change Listening Port](https://github.com/eapowertools/sportal/wiki/Change-Listening-Port) on the right._

## Setting up Sportal for a tenant

1. The first thing do once Sportal is running is to click on the setting icon on the bottom right of the screen, the setting pane should appear.  
   ![Empty Settings Pane](imgs/emptySettingsPane.png)

2. Once the setting pane appears, you can go ahead and enter in your tenant hostname (example: `jesseparis.us.qlikcloud.com`).

3. Moving over to the management console in your tenant, goto the `Integration -> Web` page and create a new web integration. You can put any value as the name, but you must put the Sportal URL as an origin. By default, this is `http://localhost:8080`, it will only change if you have changed the listening port.  
   ![Web Integration](imgs/webIntegration.png)

4. After adding the origin and clicking create, a new web integration will appear, you can copy the ID by clicking the 3 horizontal dots on the right, and selecting `Copy ID`.  
   ![Copy ID](imgs/copyID.png)

5. You can then paste this Web Integration ID into your settings pane in Sportal.  
   ![Settings Pane - part 1](imgs/settingsHalf.png)

6. The last part of the configuration is creating a new JWT Identity Provider. You will need to goto `Configuration -> Identity provider` and create a new one. The type you will choose should be `JWT`. _If this is not an option, you do not have JWT enabled on your tenant and please see the prerequisites_

7. The next step is to then copy the unique certificate that has been generated in the Sportal settings page, and pasting that into the `JWT - Certificate` field on the Create identity provider configuration panel.  
   _note that you do want to copy the ENTIRE string from the Sportal settings page_  
   ![JWT configuration](imgs/jwtConfig.png)

8. After clicking create you will be given an `Issuer` and `Key ID`. These both need to go into their respective fields on the Sportal configuration page. Note if you miss these values, you can see them by editing the IdP configuration.

9. At this point, you can click `Save` on your QCS Tenant Settings page in Sportal and Sportal is ready to be used! Click the arrows on any user to login as that user against your SaaS tenant.  
   ![Fully configured](imgs/settingsDone.png)

_note: after you have saved your settings, a `tenantData.tdf` will appear wherever you have your sportal.exe file. This file is where your settings are saved to, so you cannot delete it or you will need to reconfigure your tenant._
