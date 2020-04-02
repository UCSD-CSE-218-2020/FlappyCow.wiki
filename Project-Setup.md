Begin by installing the necessary dependencies:

 - [Android Studio 3.5+](https://developer.android.com/studio)
   - This includes everything you need:
     - Android SDK 28
     - Java Development Kit 1.8


Note: If you prefer to use IntelliJ IDEA Ultimate with the Android Plugin, that is equivalent to Android Studio. However, you will have to be much more careful about your JVM/Android SDK configuration. The JRE/JDK included in IntelliJ IDEA Ultimate is a much newer version, and has some compatibility issues with some of the frameworks used in this project. If you want to use IntelliJ IDEA Ultimate, you should make sure to install JDK 1.8 (either Oracle or OpenJDK) and ensure it is configured as your project JDK.

# Getting the Codebase

You should have received a GitHub Classroom link via Canvas. **One** person from your group should follow this link to create your team repository. When you click on it, you should see the following:

![](https://raw.githubusercontent.com/UCSD-CSE-218-2020/FlappyCow/cse218/etc/wiki/classroom.png)

Once you have chosen a team name, a copy of the template repository will be created for you. Next, make sure your team members all have access to the repository. You can find your Team settings at:

> https://github.com/orgs/UCSD-CSE-218-2020/teams/YourCoolTeamName

![](https://raw.githubusercontent.com/UCSD-CSE-218-2020/FlappyCow/cse218/etc/wiki/add-team.png)

# Opening in Android Studio

Next, open Android Studio. Select "Check out an Existing Project from Version Control" from the splash menu, as shown below:

![](https://raw.githubusercontent.com/UCSD-CSE-218-2020/FlappyCow/cse218/etc/wiki/splash.png)

Enter the Git URL for your team's repository, or use the handy "Log In to GitHub" button. 

**Note: Once you check out your project, Android Studio will need a substantial amount of time to synchronize with the build configuration, download dependencies, build indices, etc. This could take a while.**

# Set up an Android Emulator

To run FlappyCow, you will need to set up an Android emulator. From the "Tools" menu of Android Studio, select "AVD Manager", then "Create Virtual Device" in the window that opens. We suggest using the default offered emulator, which is of a Pixel 2 device.

You will be prompted to select a system image. Select **Pie**, aka API Level 28:

![](https://raw.githubusercontent.com/UCSD-CSE-218-2020/FlappyCow/cse218/etc/wiki/system-image.png)

You can leave all settings in their default state and click "Next" and then "Finish".

# Running FlappyCow

Run configurations can be selected and run from the top menu bar of Android Studio. The template code provided to you includes two run configurations out of the box:

![](https://raw.githubusercontent.com/UCSD-CSE-218-2020/FlappyCow/cse218/etc/wiki/run-configs.png)

 - Run App
   - This configuration will run FlappyCow on your currently selected emulator.
 - Run Tests
   - This configuration will run unit tests using Robolectric. 

You should make sure both of these configurations work, and use them as the basis for your own if need be. Start by checking that Run Tests works, as it is much quicker to run. 

**Note:** if you are unable to execute "Run App", and see an error about a missing activity (see below), run `File > Invalidate Caches and Restart`. After Android Studio restarts, it should work.

<img src="https://raw.githubusercontent.com/UCSD-CSE-218-2020/FlappyCow/cse218/etc/wiki/weird-error.png" width="100">

<img src="https://raw.githubusercontent.com/UCSD-CSE-218-2020/FlappyCow/cse218/etc/wiki/invalidate-cache.png" width="200">

***

> Please ensure that both Run App and Run Tests work properly! If you have any issues, please post on Piazza for the benefit of others who may be running into similar issues.