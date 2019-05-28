This wiki page will provide the required information for installing the prerequisites needed for developing using react native. This page will provide the installation information needed to install packages using [Node.js](https://nodejs.org/en/) or [Yarn](https://yarnpkg.com/en/docs/install#windows-stable). Along with this, it will have information on how to install [react native](https://github.com/facebook/react-native). 

## Contents

- [Android Development Prerequisites](#android-development-prerequisites)
- [iOS Development Prerequisites](#ios-development-prerequisites)
- [Installing Prerequisites on Windows](#installing-prerequisites-on-windows)
- [Installing Prerequisites on MacOS](#installing-prerequisites-on-macos)
- [Installing Prerequisites on Linux](#installing-prerequisites-on-linux)
- [Setting Up Android Studio](#setting-up-android-studio)
- [Getting Started](#getting-started)
- [More information](#more-information)

## Android Development Prerequisites

Android development requires [Java Development Kit](https://docs.oracle.com/javase/8/docs/technotes/guides/install/install_overview.html) to be installed.

To test applications on the android operating system the Android SDK, with API 16 or higher, is required. 

An android virtual device or a hardware device set up with USB debugging is requried for testing.

The easiest way to install the android SDK as well as create an android virtual device is to install [Android Studio](https://developer.android.com/studio) and use the SDK manager and AVD manger that is included in that.

## iOS Develoment Prerequisites 

Developing for iOS requires [XCode](https://developer.apple.com/xcode/) and macOS.

## Installing Prerequisites on Windows

On windows, python2 is required.

The following is a quick way to get set up with React Native development on windows using [Chocolatey](https://chocolatey.org/):

1. Install Chocolatey.
    * Run the following command in the command prompt as admin: ```@"%SystemRoot%\System32\WindowsPowerShell\v1.0\powershell.exe" -NoProfile -InputFormat None -ExecutionPolicy Bypass -Command "iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))" && SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"```.
    * Close the command prompt.
2. Use choco to install NodeJS, Python 2, and Java Development kit 8.
    * Run the following command in the command prompt as admin: ```choco install -y nodejs.install python2 jdk8```.
    * Close the command prompt.
3. Use npm (included in Node) to install the React Native CLI.
    * Run the following command in the command prompt: ```npm install -g react-native-cli```
4. Download and install a [Java development kit](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
5. Download and install [Android Studio](https://developer.android.com/studio).


## Installing Prerequisites on MacOS

The following is a quick way to get set up with React Native development on windows using [Homebrew](https://brew.sh/):

1. Install Homebrew.
    * Run the following command in the terminal: ``/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"```.
2. Use homebrew to install NodeJS and [Watchman](https://facebook.github.io/watchman/)
    * Run the following commands in the command prompt as admin: ```brew install node``` and ```brew install watchman```. Make sure that Node is version 8.3 or newer.
3. Use npm (included in Node) to install the React Native CLI.
    * Run the following command in the command prompt: ```npm install -g react-native-cli```
4. If developing for android, download and install a [Java development kit](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
5. If developing for android, download and install [Android Studio](https://developer.android.com/studio).
6. If developing for iOS install [XCode](https://developer.apple.com/xcode/):
    * The easiest way to install Xcode is via the Mac App Store. 
    * Installing Xcode will also install the iOS Simulator and all the necessary tools to build your iOS app.
    * Make sure that XCode is version 9.4 or newer.
7. If developing for iOS, install the command line tools for XCode:
    * Open Xcode, then choose "Preferences..." from the Xcode menu. Go to the Locations panel and install the tools by selecting the most recent version in the Command Line Tools dropdown.

## Installing Prerequisites on Linux

The following is a quick guide for setting up react native in Linux. Since linux distributions come with different package managers, the steps may be different depending on your distribution of linux.

1. Follow the [installation instructions](https://nodejs.org/en/download/package-manager/) for your Linux distribution to install Node 8.3 or newer.
2. Use npm (included in Node) to install the React Native CLI.
    * Run the following command in the command prompt: ```npm install -g react-native-cli```
3. Download and install a [Java development kit](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
4. Download and install [Android Studio](https://developer.android.com/studio).
5. Follow the [Watchman installation guide](https://facebook.github.io/watchman/docs/install.html#buildinstall) to compile and install Watchman from source.

## Setting Up Android Studio

The following is a quick guide for setting up Android Studio.

1. Install Android Studio and the Android 9 Pie SDK.
    * When you get to the following page after installing Android Studio, click on 'configure' and select 'SDK Manager'. ![image1](https://facebook.github.io/react-native/docs/assets/GettingStartedAndroidStudioWelcomeWindows.png)
    * Check 'Show package details' and make sure that under Android 9 Pie, the following are checked: 'Android SDK Platform 28', 'Intel x86 Atom_64 System Image'.
    * Select the 'SDK Tools' tab and check the box next to 'Show Package Details' here as well. Check 'Show package details' and make sure that under 'Android SDK Build-Tools' entry the following is checked: '28.0.3'.
2. Configure the ANDROID_HOME envoironment variable:
    * If on Windows, configure the ANDROID_HOME environment variable and add platform-tools to Path.
        * Open the System pane under 'System and Security' in the Windows Control Panel, then click on 'Change settings'. Open the 'Advanced tab' and click on 'Environment Variables'.
        * Click on 'New'. to create a new ```ANDROID_HOME``` user variable that points to the path to your Android SDK. By default this is ```c:\Users\YOUR_USERNAME\AppData\Local\Android\Sdk``` To find out where it is installed check the top of the 'SDK Manager' Tab in android studio from earlier.
        * Select the 'Path' variable and click 'New' and add ```platform-tools``` to the list. The default location for this folder is: ```c:\Users\YOUR_USERNAME\AppData\Local\Android\Sdk\platform-tools```
        * If this doesn't work, go to the android project folder and add a file called ```local.properties``` and put ```sdk.dir=PATH_TO_YOUR_SDK_FROM_PREVIOUS_STEP```
    * If on Linux or macOS: 
        * Add the following lines to your $HOME/.bash_profile config file:
        ```bash
        export ANDROID_HOME=$HOME/Library/Android/sdk
        export PATH=$PATH:$ANDROID_HOME/emulator
        export PATH=$PATH:$ANDROID_HOME/tools
        export PATH=$PATH:$ANDROID_HOME/tools/bin
        export PATH=$PATH:$ANDROID_HOME/platform-tools
        ```
        * Type source ```$HOME/.bash_profile``` to load the config into your current shell. Verify that ANDROID_HOME has been added to your path by running ```echo $PATH```
        * Note, if you're using a different shell to bash, you will need to edit the appropriate shell-specific config file.


3. Prepare an android device.
    * Option 1: Use Android Studio to create a virtual android device.
    * Option 2: Use your own android device.
        1. Switch your device into developer mode by going to the phones settings and tapping the android version until a popup tells you you're in developer mode.
        2. Go into the developer settings that have now appeared in the phones settings.
        3. Make sure that 'USB Debugging' is enabled.
        4. Plug your phone into your computer and do what the phone/computer says.

## Getting started

To run this application:
- Clone [this repository](https://github.com/rahulberry/HealthApp/) and navigate into the the directory using the terminal or command prompt. 
- Run the command `npm install` (or `yarn` if using yarn) to install the necessary packages.
- Run the command `react-native run-android` or `react-native run-ios` to launch the app. Make sure that a device with USB debugging is connected or that a [device emulator is running](https://developer.android.com/studio/run/managing-avds.html#viewing).

To make changes to application, open up your prefered text editor and start modifying files. Information on file structure and how the application is structured can be found on other pages in the wiki.

## More information

More information on installation can be found in the [react native documentation](https://facebook.github.io/react-native/docs/getting-started.html).

For more information on android path errors to do with missing android SDK, see the following [stack overflow page](https://stackoverflow.com/questions/27620262/sdk-location-not-found-define-location-with-sdk-dir-in-the-local-properties-fil).
