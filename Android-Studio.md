Android Studio is the official IDE for Android app development, which can be downloaded from https://developer.android.com/studio. It supports two programming languages: Java and Kotlin. As of year 2019, 90% of Android Studio users use Kotlin. But in the following we will use Java for illustration.

##### Create a FCM-Enabled App

The following steps are based on Google documents
* [Set up a Firebase Cloud Messaging client app on Android](https://firebase.google.com/docs/cloud-messaging/android/client)
* [Add Firebase to your Android project](https://firebase.google.com/docs/android/setup)
* [Receive messages in an Android app](https://firebase.google.com/docs/cloud-messaging/android/receive)

1. Start a new Android Studio project with Empty Activity template for Phone and Tablet. Choose a proper package name, and Java as Language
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
1. Log into the Firebase Console (https://console.firebase.google.com) using your Google account, create a Firebase project, then register the Android package name with an existing or a new Firebase project. (The Android package name can be found in the Properties/AndroidManifest.xml file in the Android project in the package attribute of the root node, change it if you want)
1. Download the generated config file: google-services.json and add it to the app folder
1. Create a MyFirebaseMessagingService.java file, can be in the app/src/main/java/\<mypackagename>/ folder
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
1. Build and run the project, From the Logical window, we should be able to find and record the registration token
1. The Android emulator would show this app in the foreground. Move the app to background by pressing the Home button
1. Got back to the Firebase Console, find the project that this app registered with. From the left menu, choose Grow -> Cloud Messaging, click the “Send your first message” button, Enter Notification tile and Notification text, then Click the “Send test message” button, add the registration token we got in the last step, then click the Test button
1. You should hear a sound from the emulator, and find the notification message in the system tray, taping it would bring the app to the foreground

##### Receive Firebase Message
The code above shows how to get registration token when a new token is generated. To find the registration token anytime, we can use the following code:
```java
        FirebaseInstanceId.getInstance().getInstanceId()
                .addOnCompleteListener(new OnCompleteListener<InstanceIdResult>() {
                    @Override
                    public void onComplete(@NonNull Task<InstanceIdResult> task) {
                        if (!task.isSuccessful()) {
                            Log.w(TAG, "getInstanceId failed", task.getException());
                            return;
                        }
                        
                        String token = task.getResult().getToken();
                        Log.w(TAG, "Token: " + token);
                    }
                });
```

Add the following method to the MyFirebaseMessagingService class:
```java
    @Override
    public void onMessageReceived(RemoteMessage remoteMessage) {
        Log.d(TAG, "From: " + remoteMessage.getFrom());

        // Check if message contains a data payload.
        if (remoteMessage.getData().size() > 0) {
            Log.d(TAG, "Message data payload: " + remoteMessage.getData());
        }

        // Check if message contains a notification payload.
        if (remoteMessage.getNotification() != null) {
            Log.d(TAG, "Message Notification Body: " + remoteMessage.getNotification().getBody());
        }

        // Also if you intend on generating your own notifications as a result of a received FCM
        // message, here is where that should be initiated. See sendNotification method below.
    }
```
   

