## Prerequisites

- A Qlik Tenant
- `Tenant Admin` role on the tenant
- An API Key. Instructions can be found [here](https://qlik.dev/authenticate/api-key/generate-your-first-api-key/).
- `Creation of groups` setting must be enabled on the tenant. This can be found under `Settings` on the `Qlik Administration` page.  
  `Settings -> Feature control -> Creation of groups`  
  ![Enable creation of groups](imgs/groupsSetting.png)

## Getting Sportal Running

1. The first thing you will want to do when getting started with Sportal, is to download the latest sportal release from the [releases](https://github.com/eapowertools/sportal/releases/latest) page.
   - for Windows x64 users download the `sportal.exe` file
   - for macOS arm64 users, download the `sportal-arm64` binary
   - for macOS x64 (intel) users, download the `sportal-x64` binary

_if you are looking for a release for another operating system, please reach out to the project owner_

2.  For both Windows and osX, simply just download the respective file, and double click on it to get it running. After that, open your browser of choice and navigate to `http://localhost:8080`. Below are operating specific instructions as well as if you want to run Sportal via the command line/terminal.

    #### Windows
    - The first time you run the application, you may get a Windows Defender popup - select `More Info -> Run Anyway`. You should not be prompted for this again. If the application is _entirely_ blocked, please head over to the FAQs to learn how to bypass the default windows security for the executable [here](https://github.com/eapowertools/sportal/wiki/FAQs-and-Troubleshooting).
    - To run sportal via command line, simply navigate to the folder where the executable resides and enter `sportal.exe` into the prompt.

    #### osX
    - To launch sportal on a Mac via the terminal, open a new terminal window and run `./sportal` in the folder the downloaded binary file resides in.

_if you already have an application running on port 8080, or would like to specify a different port, see [Change Listening Port](https://github.com/eapowertools/sportal/wiki/Change-Listening-Port) on the right._

## Setting up Sportal for a tenant

1. The first thing do once Sportal is running is to click on the setting icon on the bottom right of the screen, the tenant settings pane should appear. The list should be empty.  
   ![Empty Tenants List](imgs/emptyTenantsList.png)

2. Here you can add your tenant. First, by entering your tenant hostname (example: `jesseparis.us.qlikcloud.com`).

3. The API key for your respective tenant can be pasted in here. If you need help generating an API key, look at the link above in the `Prerequisites`.

4. Once the hostname and API key havee= been entered, click the `Add tenant` button.

5. Assuming everything is correct, you will have to wait a moment for sportal to configure the tenant. Once this is done, your screen should look like below, and you can close this pane.
   ![Tenant List](imgs/tenantList.png)

6. Now you are ready to use Sportal!

_note: after launching Sportal, a `tenants.tdf` will appear wherever you have your sportal executable. This file is where your settings are saved to, so you cannot delete it or you will need to reconfigure your tenant._
