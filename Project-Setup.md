# Project Setup

To setup this project, begin by installing the necessary dependencies:

 - Android Studio 3.5+
   - This includes everything you need, which is:
     - Android SDK 28
     - Java Development Kit 1.8

The included internal JRE/JDK in Android Studio 3.5+ satisfies these requirements, and it will also download the appropriate Android SDK when you first open the project.

Note: If you prefer to use IntelliJ IDEA Ultimate with the Android Plugin, that is equivalent to Android Studio. However, you will have to be much more careful about your JVM/Android SDK configuration. The JRE/JDK included in IntelliJ IDEA Ultimate is a much newer version, and has some compatibility issues with some of the frameworks used in this project. If you want to use IntelliJ IDEA Ultimate, you should make sure to install JDK 1.8 (either Oracle or OpenJDK) and ensure it is configured as your project JDK.