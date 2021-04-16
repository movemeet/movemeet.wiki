## Summary for week 7
 * * *


### Anthony
* * *
This week I refactored the some of the files for the chat feature by creating among others a MessageAdapter class. I also implemented the possibility to send pictures via the chat. Finally, I restructured our Firebase Realtime Database so that it can store the different chats (corresponding to the different sport activities). My last contribution was in fact to make sure that each created sport activity has its own dedicated chat. Finally, I also wrote a first version of the README.

On Wednesday, I also helped Roxane for retrieving the full name of a user for setting the name of the organiser in the description of the sports activity. On Thursday, I had an extra meeting with Jean-Luc to discuss the “goToChat” method that generates an error on his side. I did two useful pull request reviews for Roxane and Jean-Luc. As I faced issues while merging my code (I was the last one to merge with the main branch), Jean-Luc and Roxane helped me to resolve some of the conflicts, many thanks to them!

My time estimate for this sprint was correct. Next week I will try to begin to code earlier, during the weekend already, so that I have then more time to allocate for extra meetings with specific teammates with whom important pieces of information must be exchanged. With this, I would also have more time for the pull request reviews.


### Jean-Luc 
* * *

This week I finished the navigation with a clean menu and the integration of some Firebase functions. It took much longer than expected because of unexpected bugs.

A meeting with Anthony was very useful to debug a problem with the chat, thanks to him !

Next week, I will certainly try to fix some security issues that couldn't really be fixed this week, especially on the access to the page when a user is not logged in.


### Kepler
* * *
This week, I was tasked with making sure activities created during tests were deleted afterwards, since they were clogging up the database up to now. I was also charged with attaching the GPS recording data to a specific running activity in the backend, such that it could be displayed later as part of that activity's description.

Unfortunately, as I was working on the first task, many problems arose when attempting to run previously functioning tests locally. Several of these issues were due to improper handling of authentification and other persistent states when running the tests, meaning that we were not starting from a blank state for every test class when run in sequence. Therefore, my time this week was dedicated to finding these situation and refactoring test code to make it more robust.

Next week, I will accomplish the second task, and review some old tests to make sure they do not rely on feeble assumptions.


### Mark (Scrum master)
* * *

This week I worked with Victor on integrating the DistanceCalculator into the map in order to make this functionality accessible to the user. 

My time estimate was not very realistic, since I have misjudged the difficulty of linking the back-end capabilities with the front-end of the app. 

Next week, I hope to take this into account when estimating my workload.

### Roxane
* * *
This week I fix some problem/bug in the description of the activity and the creation of the activity. I also work on the chat, for add profile picture in messages.

The time estimate was good. I have to work with Firebase, it was the first time so I took some time for understand and Anthony help me.

For next week I hope the chat will be completely done. 


### Victor
* * *
This week I've worked on two things. Firstly, try to optimize how the activities are fetched from the database. It is useless to always fetch all activities everytime the user launches the map fragment. Now, he will only fetch all the activities when he starts the app. When he goes on the map, a new method "updateListActivities" will compare the size of the local activities list and the database to fetch only the newly added activities. To achieve this, I had to add an attribute "createdAt" to the activity class, so that we could order the database by their date of creation. 
Secondly, I've started working on the cache. This took longer than expected because I had to understand how to handle multiple permissions at the same time (i.e when the user launches the app). I also had to figure how to check if internet is connected, in a way to retrieve activities from cache instead of doing it from the database. 
I also added a few sports.

I didn't manage to make the cache fully work, mainly because it was more complicated than I thought so, and also because I faced many different problems that I first wanted to resolve before continuing. I intend to finish that next week.


### Overall team
* * *

The team has advanced greatly since our previous Sprint. Many of the functionalities that we worked on were finally integrated into the main branch and are now available to the users.

The Stand-up Meetings were very productive: we were able to present our work and collaborate on merging our code. However, we have had some issues with the test coverage: we will be sure to work on it more in the upcoming Sprints.