The following describes how to create FCM-Enabled Xamarin Forms app. The same approach also applies to Xamarin Android app.

##### Create a FCM-Enabled App

The following steps are based on Microsoft documents
* [Firebase Cloud Messaging](https://docs.microsoft.com/en-us/xamarin/android/data-cloud/google-messaging/firebase-cloud-messaging)
* [FCM Notifications Walkthrough](https://docs.microsoft.com/en-us/xamarin/android/data-cloud/google-messaging/remote-notifications-with-fcm?tabs=windows)

1. Create a new Xamarin Forms multiple platform project. Make sure to check Android in Target Platforms, and Use .NET Standard as Shared Code
1. Install the Xamarin.GooglePlayServices.Base Nuget package in the Android project
1. Install the Xamarin.Firebase.Messaging Nuget package in the Android project
1. Find the Android package name, and change if you want, from the Properties/AndroidManifest.xml file in the Android project
1. Log into the Firebase Console (https://console.firebase.google.com) using your Google account, create a Firebase project, then register the Android package name with an existing or a new Firebase project. (The Android package name can be found in the Properties/AndroidManifest.xml file in the Android project in the package attribute of the root node, change it if you want)
1. Download the generated config file: google-services.json and add it to the root folder of the Android project, and in its Properties window, change its Build Action to GoogleServicesJson (if this options does not exist, close and restart Visual Studio)
1. Modify the Properties/AndroidManifest.xml file in the Android project as follows:
   1. add the following inside the root element:
      ```xml
      <uses-permission android:name="android.permission.INTERNET" />
      ```
   1. add the following inside the application element:
      ```xml
      <receiver
        android:name="com.google.firebase.iid.FirebaseInstanceIdInternalReceiver"
        android:exported="false" />
      <receiver
        android:name="com.google.firebase.iid.FirebaseInstanceIdReceiver"
        android:exported="true"
        android:permission="com.google.android.c2dm.permission.SEND">
        <intent-filter>
          <action android:name="com.google.android.c2dm.intent.RECEIVE" />
          <action android:name="com.google.android.c2dm.intent.REGISTRATION" />
          <category android:name="${applicationId}" />
        </intent-filter>
      </receiver>
      ```
1. Create a MyFilebaseIIDService.cs file in the root folder of the Android project, with the following class definition inside age namespace clause, this class will record the registration token
   ```C#
    [Service]
    [IntentFilter(new[] { "com.google.firebase.INSTANCE_ID_EVENT" })]
    [Obsolete]
    public class MyFirebaseIIDService : FirebaseInstanceIdService
    {
        const string TAG = "MyFirebaseIIDService";

        [Obsolete]
        public override void OnTokenRefresh()
        {
            var token = FirebaseInstanceId.Instance.Token;
            Log.Debug(TAG, "Token: " + token);
            SendRegistrationToServer(token);
        }
        void SendRegistrationToServer(string token)
        {
            // Add custom implementation, as needed.
        }
    }
   ```
1. Build and run the Android project, From the Output window, we should be able to find and record the registration token
1. The Android emulator would show this app in the foreground. Move the app to background by pressing the Home button
1. Got back to the Firebase Console, find the project that this app registered with. From the left menu, choose Grow -> Cloud Messaging, click the “Send your first message” button, Enter Notification tile and Notification text, then Click the “Send test message” button, add the registration token we got in the last step, then click the Test button
1. You should hear a sound from the emulator, and find the notification message in the system tray, taping it would bring the app to the foreground
