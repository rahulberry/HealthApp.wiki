This page contains the information related to how the application is layed out.

## Contents
- [Patient Side of the Application](#patient-side-of-the-application)
  - [Main Activity Page](#main-activity-page)
  - [Second Activity Page](#second-activity-page)
  - [Feedback Page](#feedback-page)
  - [Profile page](#profile-page)
  - [Events Page](#events-page)
  - [Chat Page](#chat-page)
  - [Stats Page](#stats-page)
- [Health Practitioner Side of the Application](#health-practitioner-side-of-the-application)
  - [Patient Information Screen](#patient-information-screen)
  - [Events Information](#events-information)
  - [Chats Section](#chats-section)

## Patient Side of the Application

### Main Activity Page

To begin with, the app opens with the Main Activity page, were the user will be presented with a donut-pie chart, which is broken down into different colored sections to represent each member’s contribution. The number, in the center of the chart, represents the percentage of the distance covered in the current city. Following this, the user can see the current virtual city they are walking through, how far into the city they have walked, as well as the exact distance left to move on to the next city.  
    
In addition, the progress made by the user's group, through the landmarks in each city, is depicted using a vertical progress bar. Finally, a list of cities that are virtually reached (colored) and left (greyed out) can be found at the end of the page. 

### Second Activity Page

Upon pressing the "Start Activity" button, the app navigates to the Second Activity Page, responsible for tracking the progress of the user, during each exercise routine. A circular progress bar is provided to visualize the progress made by the user during the activity. This is measured relative to the total distance they were set to travel by the community or their doctor. Following this a real-time measurement (updated every 10 meters) of the distance travelled by the user and the current pace at which they are travelling, are provided.  

For proper treatment of intermittent claudication, the user must also maintain a certain pace while undertaking an activity. This can be set by whoever creates an event for the user/user's group to participate in (I.e. someone within the patient community or the doctor). During the walk, if the user starts walking slower than this threshold, the phone will gently remind you, through haptic feedback, to increase your pace. 

In addition, the user can also keep track of the number of breaks they take during each event. 

Finally, in case the user requires immediate medical attention, an emergency button can be used to call for an ambulance.

### Feedback Page

In order for the doctor to better assess the improvement made by the patient over the course of various events they participate in, the patient is asked to provide feedback for the corresponding activities.  
    
The feedback page begins with finding out the key reason for ending the activity. The user is presented with 4 reasons from which to choose from. 

Following this, a continuous slider is used to allow the user to rate the leg pain they experienced out of 100. As the pain experienced is not compared across different patients, but only compared over time of one individual, the subjectivity associated with the pain scale is not an issue. Finally, an emoticon above the slider updates both color and expression as the slider value changes, giving the user a perspective of the severity of pain they experienced.   

### Profile page

As users complete their exercise routines, they are awarded medals for completing various milestones, encouraging them to walk further. A circular bar around each medal is used to illustrate how close they are to achieving these goals.

Various different medals are awarded in the attempt to encourage users to excel in different aspects of their activity

### Events Page

Users can organize events for their group members to take part in. They need to select the date, time, name of event, target pace and distance and starting location. This feature allows users to take initiative and motivate their peers to take part in as many activities as possible, thus amplifying the effects of collaborative action. 

In addition, the Events section is broken down into two parts: **All Events** and **My Events**. Users have access to upcoming events - where and when they are scheduled and let the group know if they can attend or not. If the event is marked as ‘Going’, it will be added to the ‘My Events’ tab and the current user's name will be added to the list of attendees. Finally, should the user wish to find out more information about a specific event, they just tap on that event. Upon tapping, they can find information on date, and time of the event, target pace and distance, and finally the starting point coordinates with that pointed out on a nap.  

### Chat Page

Users can communicate both with their group as well as their doctor through a chat interface. 

The chat interface allows the user to communicate with other group members without having to share their person information like their mobile numbers. It can be used to update members on how far the user is from the agreed upon meeting point, or just to catch up with them.

### Stats Page

Self-supervision and collaborative action are further exemplified by the Stats section of the app.  

Self-supervision takes the form of the 'Personal Stats' page where the user can keep track of their performance over past event. A bar chart depicts the progress made over past events. By tapping a specific bar, the user will find the date and corresponding distance travelled. 

On the other hand, the 'Group Stats' is an example of collaborative action. Each member of the patient group can find the accumulated performance of the group. Should anyone feel unsatisfied with the progress made by the group, they can create events for the group members to participate in, encouraging patients to exercise more. 

## Health Practitioner Side of the Application

### Patient Information Screen

The practitioner is presented with a flat list of their patients when the app is opened. This home screen ensures that the practitioner can immediately access information about any of their patients as soon as they open the app. 

Further information about patients can be obtained by tapping through on one of the cards. This will allow the practitioner to gain an insight on various patient statistics such as absolute walking distance, pain felt during activities, number of breaks taken during an activity and other feedback that the patient provides on activity completion. 

Similar to the patient stats screen a bar graph has been used to display the patients absolute walking distance. A bar can be tapped on to gain further information about the feedback that the patient has provided for that particular event as described earlier. 

Whilst a bar graph is used to display absolute walking distance, a line graph has been chosen to display variations in patient leg pain. The line graph has been chosen after taking user feedback into account from a practitioner and surgeon. The doctor does not need to consider the absolute pain on a scale of a hundred, however the gradual changes in the pain that the patient feels is integral information. 

### Events Information

As the patients are added to the app the practitioner will set up events to help stimulate exercise within the group. On this screen the practitioner is able to set events for patients with goal walking distances and paces. Over time the patient will feel less pain for fixed distances and the doctor will be able to set new events with higher paces and distances, thus pushing the patient beyond their pain threshold to improve their condition.

Initially this page is used by the doctor to set up events for the patient community, but eventually responsibility will be shifted to patients in the group to set up their own activities. However, the practitioner will be able to create events to push patients out of their comfort zone.

### Chats Section

The practitioner is able to chat directly to their patients through this interface. The chat has been built using firebase in order to ensure that the patient and practitioner can always communicate when required. The practitioner can simply give the patient a 'patt on the back' to help motivate them to continue exercising and improving their condition. 

Furthermore, once the practitioner has analysed the patients progress they can make a new diagnosis or call them in for an appointment directly through the app saving the NHS time and money. 
