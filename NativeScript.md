NativeScript (https://www.nativescript.org) is a npm package. There is a web site called NativeScript Playground (https://play.nativescript.org) that allows people to try NativeScript without installing anything on local machine. It is a nice remote IDE where you can add, delete, edit components and services, and see the app from your phone. It also saves your work in versions. But in the following, I will focus on developing and building from local machine in cmd and VS Code. NativeScript apps can be developed using several popular SPA frameworks. Here we consider using NativeScript with Angular.

##### Installation and Setup

1. Install the NativeScript package globally:
   ```cmd
   npm install -g nativescript
   ```
1. (Office only) Enter proxy setting
   ```cmd
   tns proxy set
   ```
   then enter Url, Username and Password following the prompts. Notice Url should include protocol and port number (e.g. http://mycompany.com:8080)
1. (Office only) Set the following environment variable would greatly improve the speed of creating project and building app (from one hour to five minutes). Run the following in command line:
   ```cmd
   setx NO_UPDATE_NOTIFIER 1
   ```
   Close the command line window to make the change effective. I tried to change environment variables in the control panel, but it seems the new value is not saved
1. Install Android SDK if missing and set the ANDROID_HOME environment variable. Since I already have it installed from Visual Studio 2019 with Xamarin installation, just need to set ANDROID_HOME
   ```cmd 
   setx ANDROID_HOME "C:\Program Files (x86)\Android\android-sdk"
   ```
1. Install JDK if missing and set the JAVA_HOME environment variable. The Visual Studio Xamarin installation includes installation of a JDK since Xamarin needs it. We can find its path from "Java Development Kit Location" in Visual Studio menu Tools->Options->Xamarin->Android Settings, simply needs to set JAVA_HOME:
   ```cmd 
   setx JAVA_HOME "C:\Program Files\Android\Jdk\microsoft_dist_openjdk_1.8.0.25"
   ```
1. (Office only) Add proxy info to the gradle wrapper setting in C:\Users\mynetworkusername\AppData\Roaming\npm\node_modules\nativescript\vendor\gradle-plugin\gradle\wrapper\gradle-wrapper.properties:
   ```
   systemProp.http.proxyHost=myproxyservername
   systemProp.http.proxyPort=myproxyserverport
   systemProp.http.proxyUser=myproxyserverusername
   systemProp.http.proxyPassword=myproxyserverpassword
   systemProp.https.proxyHost=myproxyservername
   systemProp.https.proxyPort=myproxyserverport
   systemProp.https.proxyUser=myproxyserverusername
   systemProp.https.proxyPassword=myproxyserverpassword
   ```
1. (Office only) Add proxy info to the gradle setting in C:\Users\mynetworkusername\.gradle\gradle.properties (create one if not exists):
   ```
   org.gradle.daemon=true
   org.gradle.parallel=true
   systemProp.http.proxyHost=myproxyservername
   systemProp.http.proxyPort=myproxyserverport
   systemProp.http.proxyUser=myproxyserverusername
   systemProp.http.proxyPassword=myproxyserverpassword
   systemProp.https.proxyHost=myproxyservername
   systemProp.https.proxyPort=myproxyserverport
   systemProp.https.proxyUser=myproxyserverusername
   systemProp.https.proxyPassword=myproxyserverpassword
   ```

##### Create a FCM-Enabled App
1. Create NativeScript project
   ```cmd
   tns create ns1 --ng
   cd ns1
   Code .
   ```
1. Install additional packages in order to use ng-cli commands such as `ng g component`:
   ```cmd 
   npm i -D @schematics/angular
   npm i -D @nativescript/schematics
   ```
1. Install the NativeScript plugin to support FCM (see https://github.com/EddyVerbruggen/nativescript-plugin-firebase):
   ```cmd 
   tns plugin add nativescript-plugin-firebase
   ```
   You will be prompted for a bunch of questions. Remember to answer Yes to the following two questions that related to Android and Messaging:
   * Are you using Android? (y/n)
   * Are you using Firebase Cloud Messaging? (y/n)
1. Log into the Firebase Console (https://console.firebase.google.com) using your Google account, create a Firebase project, then register the Android package name with an existing or a new Firebase project. (The Android package name can be found in the nativescript/id field in package.json, change it if you want)
1. Download the generated config file: google-services.json and save it to the App_Resources/Android folder
1. add to src/app/app.component.ts:
   ```typescript
   import * as firebase from "nativescript-plugin-firebase";
   ```
   ```typescript
   ngOnInit(): void {
       firebase.init({
           onPushTokenReceivedCallback: function (token) {
               console.log("Firebase push token: " + token);
           }
       }).then(
           instance => {
               console.log("firebase.init done");
           },
           error => {
               console.log(`firebase.init error: ${error}`);
           }
       );
   }
   ```
1. Start an Android emulator (seems optional now)
1. Build and run the project
   ```cmd
   tns run android --emulator
   ```
   We better run this command in VS Code Terminal instead of the command line, then we can easily copy the registration token
1. The Android emulator would show this app in the foreground. Move the app to background by pressing the Home button
1. Go back to the Firebase Console, find the project that this app registered with. From the left menu, choose Grow -> Cloud Messaging, click the “Send your first message” button, Enter Notification tile and Notification text, then Click the “Send test message” button, add the registration token we got in the last step, then click the Test button
1. You should hear a sound from the emulator, and find the notification message in the system tray, taping it would bring the app to the foreground