NativeScript is a npm package. There is a web site called NativeScript Playground (https://play.nativescript.org) that allow people to try NativeScript without install anything on your local machine. It is a nice remote IDE where you can add, delete, edit components and services, and see the app from your phone. It also saves your work in versions. But in the following, I will focus on develop and build from local machine.

##### Installation and Setup

1. Install the NativeScript package globally:
   ```cmd
   npm install -g nativescript
   ```
1. (Office only) Enter proxy setting
   ```cmd
   npm proxy
   ```
   then enter the information following the prompts
1. (Office only) Set the following environment variable would greatly improve the speed of creating project and building app (from one hour to five minutes). Run the following in command line:
   ```cmd
   setx NO_UPDATE_NOTIFIER 1
   ```
   Close the command line window to make the change effective


##### Create a FCM-Enabled App
1. Create project
   ```cmd
   tns create ns1 --ng
   ```

