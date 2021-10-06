## Client ID - FedRAMP Compliant
Please contact developer support team for generation of client ID.

## Setup Managed Configuration in Android for FedRAMP
1.	App Config is an industry solution for application security and configuration supported by leading EMM (Enterprise mobility management) providers and app developers.

2.	Managed configurations provide an interface for IT admins to configure app settings from their MDM (Mobile Device Management) console. 

3.	MDM manages all the features of the device while EMM manages the entire device.

4.	For details of App config: https://www.appconfig.org/android/

5.	To setup the Managed Configuration: https://developer.android.com/work/managed-configurations

6.	To test Managed configuration: https://github.com/googlesamples/android-testdpc 

## Steps to test managed configuration using sample application:

1.	Install the Device Policy Control sample app provided by google:
https://github.com/googlesamples/android-testdpc 

2.	Follow the steps provided in the sample application and create work profile in your device.<br/><br/>
<img src="https://github.com/webex/webex-android-sdk-example/blob/master/images/DPC-app.png" width="40%" height="40%"><br/><br/>

3.	To verify the work profile is installed in your device, you can use adb command from terminal: <b>adb shell pm list users</b>.<br/><br/>
<img src="https://github.com/webex/webex-android-sdk-example/blob/master/images/user-info.png" width="100%" height="100%">

4.	Two users should be listed. You will get the user Info as shown above. It will contain the user ID which will be used for installing application in work profile. Here in example: “0” and “12” are the user-ids.

5.	To install the application in work profile use: <b>adb install --user 12 kitchenSink-debug.apk</b>

6.	After successful installation of application you will see the application in work profile tab.<br/><br/>
<img src="https://github.com/webex/webex-android-sdk-example/blob/master/images/KS-app.png" width="40%" height="40%"><br/><br/>

7.	Go inside the Test DPC sample application and search for Managed configuration field.<br/><br/>
<img src="https://github.com/webex/webex-android-sdk-example/blob/master/images/manage-config.png" width="40%" height="40%"><br/><br/>

8.	Inside <b>Managed configuration</b> from the drop down select the installed application whose configuration you want to change dynamically.<br/>
<b>NOTE:</b> Here in the list, the applications which supports app configuration will appear.<br/><br/>
<img src="https://github.com/webex/webex-android-sdk-example/blob/master/images/manage-config-list.png" width="40%" height="40%"><br/><br/>

9.	After selecting the application from the drop down list, it will load all configuration which are been supported by the selected application.<br/><br/>
<img src="https://github.com/webex/webex-android-sdk-example/blob/master/images/manage-config-app.png" width="40%" height="40%"><br/><br/>

10.	You can load the manifest configuration by clicking on <b>Load Manifest Restrictions</b>. It will load the default value of configurations from the application manifest.<br/><br/>
<img src="https://github.com/webex/webex-android-sdk-example/blob/master/images/manage-config-app.png" width="40%" height="40%"><br/><br/>

11.	To change the value of the configuration, click on the edit pencil button.<br/><br/>
<img src="https://github.com/webex/webex-android-sdk-example/blob/master/images/manage-config-edit.png" width="40%" height="40%"><br/><br/>

12.	Alert dialog will appear with key and value. Here in example we are changing the boolean kind of value. So, the value can be true or false. After setting the value click on save button.<br/><br/>
<img src="https://github.com/webex/webex-android-sdk-example/blob/master/images/manage-config-property.png" width="40%" height="40%"><br/><br/>

13.	After clicking on save button of alert dialog, it will disappear and will come back to main configuration view of application.<br/><br/>
<img src="https://github.com/webex/webex-android-sdk-example/blob/master/images/manage-config-app.png" width="40%" height="40%"><br/><br/>

14.	To apply the value to the installed application, click on save button and toast will appear which will tell the status of configuration applied to application.<br/><br/>
<img src="https://github.com/webex/webex-android-sdk-example/blob/master/images/manage-config-save.png" width="40%" height="40%"><br/><br/>

15.	After setting the value, go back and open installed application. Application will read the latest value which is been set by the configuration control application.