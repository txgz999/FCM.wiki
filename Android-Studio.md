Android Studio is the official development tool for Android development, which can be downloaded from https://developer.android.com/studio. It supports two programming languages: Java and Kotlin. As of year 2019, 90% of Android Studio users use Kotlin. But in the following we will use Java for illustration.

##### Create a FCM-Enabled Client

Based on Google documents
* [Set up a Firebase Cloud Messaging client app on Android](https://firebase.google.com/docs/cloud-messaging/android/client)
* [Add Firebase to your Android project](https://firebase.google.com/docs/android/setup)

1. Start a new Android Studio project with Empty Activity template for Phone and Tablet. Choose a proper package name, and Java as Language
1. Log into the Firebase Console (https://console.firebase.google.com) using your Google account, create a Firebase project, then register the Android package name with an existing or a new Firebase project. (The Android package name can be found in the Properties/AndroidManifest.xml file in the Android project in the package attribute of the root node, change it if you want)
1. Download the generated config file: google-services.json and add it to the app folder
1. Modify build.gradle in the project root folder to add the following line in the dependencies section (If you have difficulty to find this file, make sure you choose Project option from the left File panel):
   ```
   classpath 'com.google.gms:google-services:4.3.3'
   ```
1. Modify app/build.gradle to add the following line new the top of the file:
   ```
   apply plugin: 'com.google.gms.google-services'  // Google Services plugin
   ``` 
   and the following line in the dependencies section:
   ```
   implementation 'com.google.firebase:firebase-messaging:20.1.2'
   ```
1. Now click the Sync Now link on the top-right corner
1. Create a MyFirebaseMessagingService.java file, can be in the app/src/main/java/<mypackagename>/ folder
   ```java
   public class MyFirebaseMessagingService extends FirebaseMessagingService {
       private static final String TAG = "MyFirebaseMsgService";
       
       @Override
       public void onNewToken(String token) {
           Log.d(TAG, "Refreshed token: " + token);  
           sendRegistrationToServer(token);
       }
       private void sendRegistrationToServer(String token) {
          // TODO: Implement this method to send token to your app server.
       }
   }
   ```
1. Modify the app/src/AndroidManifest.xml file to add the following in the application element:
   ```xml
   <service
     android:name=".MyFirebaseMessagingService"
     android:exported="false">
     <intent-filter>
       <action android:name="com.google.firebase.MESSAGING_EVENT" />
     </intent-filter>
   </service>
   ```

   

