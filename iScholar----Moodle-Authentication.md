# iScholar <> Moodle Authentication <br>Quick guide

The **iScholar <> Moodle Authentication** integration aims to allow students and teachers to directly access Moodle from their own iScholar interfaces. This guide will demonstrate, step-by-step, the procedures for install, activate and deactivate the integration in your iScholar system and Moodle.

Before your start make sure you meet the following requirements:
* Have an installation of Moodle on a server accessible from the Internet;
* Have administrative access to the Moodle site referred to in the previous item;
* Have access permission to manage tokens in your iScholar system.

## Activating the integration

First you will need to install the **iScholar <> Moodle Authentication** plugin on your Moodle site, proceeding as follows:

* Download the **iScholar <> Moodle Authentication** plugin by clicking [here](https://github.com/SistemaiScholar/moodle-ischolar_authentication/raw/main/dist/auth_ischolar-latest.zip). Save the zip file to an easily accessible folder on your computer.
* Access your Moodle website by using an administrator account. 

* From the left column menu, click `Site Administration`.
* Click on the `Plugins` option.
* Click `Install Plugins`.

![Image-1](https://github.com/SistemaiScholar/moodle-auth_ischolar/blob/main/docs/image1.png)

* Drag the file you downloaded in the previous step to the area indicated in the figure below and click the `Install plugin from ZIP file` button.

* Click on the `Continue` button.

* If the `Current Version Information` screen appears, just click the `Continue` button at the bottom of the page.
* If the `Plugin Verification` screen appears, just click the `Update Moodle Database Now` button.

* If the screen shown below appears, click `Continue`. 

After the procedure described above, you will have installed the plugin. Now it will be necessary to configure it in order to establish a connection between the iScholar and Moodle systems. To do this, follow the steps below: 

* Access your iScholar system and from the `Administration` menu click on the `Settings` option.

* Click the `Manage tokens` button.

* On the Token Management page, click the `+ register` button if there is no valid token for the `iScholar <> Moodle Authentication` service.
* To create a new token, select the `iScholar <> Moodle Authentication` integration and optionally set an expiration date for this token. Click Save.

* Once the token is generated, you will be redirected to the previous page. Click on the icon shown in the figure below to copy the created token.

* Back in your Moodle site, in the `Site Administration` screen, `Plugins`, click on the `iScholar Authentication <> Moodle` plugin link to access the settings page.

* In the plugin settings screen that opens (figure below), check the `Enabled` option, paste the copied token into the text box of the `iScholar Token` field and click `Save changes`. 

Following the above procedure the plugin will automatically configure both Moodle and iScholar systems. To check the configuration status and ensure its correctness, simply access this plugin configuration page again. At the bottom of the page you should see something like the following figure: 

If any of the items in the `Configuration Status` fails, check if the token in use is valid and click on the `Fix configurations` button that will appear right below the last item. The plugin should automatically fix the flaws.

Once the integration is enabled and correctly configured, the student and teacher panels on theirs iScholar interfaces will now display the `Moodle` item in the options menu (left column of the page). By clicking on the item, the student or teacher will be automatically authenticated and redirected to their Moodle page. 