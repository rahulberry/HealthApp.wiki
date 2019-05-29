This page contains the information related to the structure of the application code and how to add new features.

## Contents
- [Structure of the Project](#structure-of-the-project)
  - [Actions](#actions)
  - [Reducers](#reducers)
  - [Assets](#assets)
  - [Navigation](#navigation)
  - [Components](#components)
    - [```commonComponents```](#commoncomponents)
    - [```auth_components```](#authcomponents)
    - [```PractitionerNav```](#practitionernav)
    - [```PatientNav```](#patientnav)
- [Links to packages that are used in the Orbis Health App](#links-to-packages-that-are-used-in-the-orbis-health-app)
- [More information](#more-information)

## Structure of the Project

Most of the actual project files are kept in the ```src``` directory of the main project directory. Within the ```src``` directory their are five sub-directories: ```actions```, ```assets```, ```components```, ```navigation```, and ```reducers```.

### Actions

This directory contains the [actions](https://redux.js.org/basics/actions) needed to use [Redux](https://redux.js.org/). Actions are payloads of information that send data from your application to your store. They are the only source of information for the store. Actions have a type property that indicates what type of action being performed. These are typically defined using string constants. For more information on how actions work, see the [Redux tutorial on Actions](https://redux.js.org/basics/actions).

This directory contains the following files:
- ```AuthActions.js```: This contains the actions required for the authentication parts of the application.
- ```ChatActions.js```: This contains the actions required for the messaging part of the application.
- ```index.js```: This exports all the actions.
- ```types.js```: This contains the types that are used in ```AuthActions.js``` and ```ChatActions.js```.

### Reducers

This directory contains the [reducers](https://redux.js.org/basics/reducers) needed to use [Redux](https://redux.js.org/). Reducers specify how the application's state changes in response to actions sent to the store. This is because actions only describe what happened, but don't describe how the application's state changes. For more information on how actions work, see the [Redux tutorial on Reducers](https://redux.js.org/basics/reducers).

This directory contains the following files:
- ```AuthReducers.js```: This contains the reducers required for the authentication parts of the application.
- ```ChatReducers.js```: This contains the reducers required for the messaging parts of the application.
- ```index.js```: This exports all the reducers.

### Assets

This directory contains the assets for the project. This includes various images that are used in the application as well as a subdirectory containing the custom fonts that are used.

### Navigation

This directory contains three files that are used for controlling the navigation parts of the application. They are broken down into the Patient navigation part and the Practitioner navigation part. 

This direction contains the following files:
- ```BasePatient.js```: This file imports all the patient specific files from the components directory and makes them into a Tab Navigator for swiping through the pages.
- ```BasePractitioner.js```: This imports all the health practitioner specific files from the components directory and makes them into a swipable Tab Navigator for swiping through the pages.
- ```AppNavigator.js```: This file imports several files from components including the login pages for the patient and health practitioner. It then creates an app container that contains all the login pages as well as the ```BasePatient``` and ```BasePractitioner``` navigators.

### Components

This directory contains all the javascript files for each of the pages in the application. This directory contains three files and four subdirectories. The files are:
- ```AuthPatient.js```: This contains the Login page for the Patient.
- ```AuthPractitioner.js```: This contains the login page for the Health Practitioner.
- ```Header.js```: This file contains a custom component that can be used as a header instead of the default React Native one. It is exported for use in any other file.

The four subdirectories include: ```auth_components```, ```commonComponents```, ```PatientNav```, and ```PractitionerNav```.

#### ```commonComponents```

This directory contains components that are used in many different locations in the application. There are three custom components:
- ```Button.tsx```: This file contains a custom component that makes a button that works on both Android and iOS
- ```ButtonWithMargin.tsx```: This file imports ```Button.tsx``` and adds a margin to it.
- ```HeaderButton.tsx```: This contains a component that creates a header button.

#### ```auth_components```

This directory contains the pages used for authentication. There are three javascript files and a subdirectory called ```components``` that contains three custom components: ```CustomButton.js```, ```CutomTextInput.js```, and ```TouchableView.js```. These are self explanatory and are used only in the login pages.

The three javascript files are:
- ```Opening.js```: This is the default login opening screen that contains the Login and Create Account buttons.
- ```LoginForm.js```: This file contains what appears when the user taps the Login button on the Login Screen.
- ```SignupForm.js```: This file contains what appears when the user taps the Create Account button on the Login Screen.

#### ```PractitionerNav```

This directory contains all the files that are used in the Health Practitioner section of the application. There are five subdirectories and four javascript files. 

- The ```assets``` folder contains: a folder called ```animations``` which contains reaction emojis for messages; a folder called ```fonts``` which contains the fonts used by in this par tof the application; a folder called ```images``` that contains various images that are used.
- The ```Avatar``` folder contains: a javascript file called ```Avatar.js``` that contains a component for creating avatars in the messaging section; a javascript file called ```index.js``` that exports the Avatar component; and ```styles.js``` that contains the custom style information that is used in the Avatar component.
- The ```config``` folder contains three files used for configuration in this section of the application: ```images.js``` imports images from the assets folder; ```metrics.js``` returns information on the screen dimensions; and ```styles.js``` that contains the style information for this section.
- The ```ContactList``` folder contains: ```ContactList.js``` that creates a contact list component; ```UserItem.js``` that creates the item components that are used in the lists; ```styles.js``` that provides the style information used by the Contact List; and ```index.js``` that exports the Contact List.
- The ```GroupsList``` folder contains: ```GroupstList.js``` that creates a component that contains a list of groups; ```GroupItem.js``` that creates the item components that are used in the group list; ```styles.js``` that provides the style information used by the Group List; and ```index.js``` that exports the Group List.

The four javascript files in the ```PractitionerNav``` directory are:
- ```ChatsDoctor.js```: This file contains the page that is used for direct messaging between the health practitioner and any of the patients.
- ```EventsDoctor.js```: This file contains the page that is used to create a list of all the groups. It allows the health practitioner to view statistics and event information for each of the groups.
- ```Fire.js```: This file contains all the functions that are used in for accessing and modifying the Firebase that is used to store patient information and messaging.
- ```PatientList.js```: This file contains the list of patients for the health practitioner to use.


#### ```PatientNav```



## Links to packages that are used in the Orbis Health App



## More information

For troubleshooting information, see the [troubleshooting wiki page](https://github.com/rahulberry/HealthApp/wiki/Troubleshooting).