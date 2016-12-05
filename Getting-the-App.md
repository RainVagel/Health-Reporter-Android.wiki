By default Android does not allow a user to install applications that are not on the Google Play Store. So first you must allow the installation of third party applications. To do that “Menu” > “Settings” > “Security” > check “Unknown Sources”.

The APK file can be taken from our GreenhouseCI page or downloaded from here: [Dropbox link](https://www.dropbox.com/sh/8cjpywdha8pyy70/AAA8ryrtlP9nboI6-m0r6rxBa?dl=0). Then transferred by USB to the phone and finally the phone should install it when you click on the file on the phone.

If you want to build the application through the command line, you can move to the projects folder and run ./gradlew assemble. This will build the project.

Alternatively you can clone the repository, open it with Android Studio and then either run it on the emulator or on your phone. If you haven't ran anything through Android Studio with the emulator before, then first create a new one. You can find more specific instructions here: [android developer](https://developer.android.com/training/basics/firstapp/running-app.html)

**PS: Current version supports upwards from SDK version 24.**