The Android SDK can be integrated in minutes to enable reporting of key application metrics.
Setup

##Manual Integration


NOTE: Please include Android v4 Support Library (revision 19.1.0) or greater in your application project. Click here for more information on support libraries.

1.	Obtain a Pyze App Key for your Application
2.	Download the latest version of the Android SDK
3.	Drop the jar file into your app project's lib directory
4.	Add the jar file to the project’s build path
5.	In your application’s AndroidManifest.xml, add the Pyze App key as Meta Data

* Via Android Studio: 

* Via Eclipse: Select AndroidManifest.xml from the Package Explorer. Select the Applications tab. Under Application Nodes, click Add. Select ‘Meta Data’ and press ‘OK’. Select the new ‘Meta Data’ item from the list and change its name to ‘pyzeAppKey’ and set is value to the key you obtained in step 1.

* Manually: In AndroidManifest.xml, add the following inside the application tag:

**<meta-data android:name="pyzeAppKey " android:value=" Key Obtained in STEP 1"/>**

6.	In your application’s AndroidManifest.xml, ensure that Internet permissions are enabled for the application. (If your app already supports internet access, this permission should already be listed).
Via Eclipse: Select AndroidManifest.xml from the Package Explorer.  Select the Permissions tab, Click Add. Select Uses Permission and hit OK. Under Name, enter android.permission.INTERNET.
Manually: In AndroidManifest.xml, add the following after the other uses tags:

**<uses-permission android:name="android.permission.INTERNET" />**
 
