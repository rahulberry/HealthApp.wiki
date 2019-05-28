This page will cover how to troubleshoot some of the problems that arose multiple times during development.

## Contents
- [SDK location not found](#sdk-location-not-found)
- [Failed to create directory](#failed-to-create-directory)
- [npm Maximum call stack size exceeded](#npm-maximum-call-stack-size-exceeded)
- [Unable to resolve module `react-native-gesture-handler`](#unable-to-resolve-module-react-native-gesture-handler)
- [AIRMap not found in UIManager](#airmap-not-found-in-UIManager)
- [RNSVG not found in UIManager](#rnsvg-not-found-in-UIManager)


## SDK location not found. 

Sometimes during the setup of android studio, an error to do with the Android SDK not being found will appear. It looks like this 

```
Error: SDK location not found. Define location with sdk.dir in the local.properties file or with an ANDROID_HOME environment variable.
```
To solve this issue, go to the android folder in the project file and add a file called ```local.properties```. In this file type the following:

On windows:
```sdk.dir=C\:\\Users\\USER_NAME\\AppData\\Local\\Android\\sdk```

On MacOS:
```sdk.dir = /Users/USER_NAME/Library/Android/sdk```

On Linux:
```sdk.dir = /home/USER_NAME/Android/Sdk```

Where ```USER_NAME``` is your computers username. If the SDK was installed somewhere else then you need to make sure that you file path. This can be found on the SDK Manager page of the Android Studios settings.

## Failed to create directory.

Sometimes if there have been changes in the path of the Android source folder, an error will appear similar to this:

```
Failed to create directory: project\android\app\build\intermediates\res\merged\debug\values :app:mergeDebugResources FAILED
```

In order to fix this, navigate into the project directory and where your android folder is located and run the following command:
```
cd android && gradlew clean && cd .. && react-native run-android
```

This will clean the gradle and should fix the issue.

## npm Maximum call stack size exceeded

This error seems to arise randomly when trying ```npm install``` and breaks npm for the project. It looks like this:
```
error Maximum call stack size exceeded
```

Whilst multiple different methods to sovle it are recommended on StackOverflow, non of them worked. The quickest solution is to save a copy of the src folder with the actual javascript in it and delete the entire project from your computer. Then reclone the GitHub repository, and add in the work you saved from when you got the error. This fixed the issue every time.

## Unable to resolve module `react-native-gesture-handler`

Sometimes when installing ```react-native-navigation``` the following error occurs:
```
Error: Unable to resolve module `react-native-gesture-handler`
```

For some reason ```react-native-navigation``` doesn't install one of it's prerequisite modules. To solve this just install the missing module with npm:
```
npm install react-native-gesture-handler
npm link react-native-gesture-handler
```

## AIRMap not found in UIManager

In XCode, sometimes there is an issue with linking the packages. The following error occurs
```
Invariant Violation: requireNativeComponent: "AIRMap" was not found in the UIManager.
```

This is an issue with the linking of the files when running ```react-native link``` and the problem must be fixed manually. To do this do the folloowing:

1. In the XCode project, right click ```libraries``` and click ```Add Files to PROJECT_NAME```. Look under ```node_modules/react-native-maps/lib/ios``` and add ```AIRMaps.xcodeproj```
2. Add ```libAIRMaps.a``` to ```Build Phases -> Link Binary With Libraries```.
3. Click on ```AIRMaps.xcodeproj``` in ```Libraries``` and go to the ```Build Settings``` tab. Double click on the text to the right of ```Header Search Paths``` and verify that it has ```$(SRCROOT)/../../react-native/React``` as well as ```$(SRCROOT)/../../react-native/Libraries/Image```. If they aren't there, then add them. 
4. Whenever you want to use it within code now, you can put ```var MapView = require('react-native-maps');```

## RNSVG not found in UIManager
Sometimes the following error will occur:

```
Invariant Violation: requireNativeComponent: "RNSVG" was not found in the UIManager.
```

This is a problem with linking packages. To solve this problem manually link the ```react-native-svg-charts```.