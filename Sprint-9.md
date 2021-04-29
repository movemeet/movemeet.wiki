## Summary for week 9
 * * *


### Anthony
* * *
First of all, we tried with Roxane and Jean-Luc on Friday 23rd of April to fix the issue related to Firebase version inducing our merges to fail at the end of sprint 8. But that was without any success… This error seems to persist and we are not sure how to fix it. Apart from that, my job during this week was to make sure that the list of participants was synchronized with Firebase Firestore. Additionally, I also implemented the fact that the organizer of an activity is automatically registered to his activity when he creates it. I also cleaned and improved the stability of the user account deletion from ProfileActivity. Apart from that I created a new test including an image picker and cleaned (among others with “Optimize Imports” and “Reformat Code”) and documented my code (e.g. classes such as: FirebaseInteraction, MessageAdapter, MessageViewHolder, etc.).

On Wednesday, I questioned Kepler about the Activity class for modifying its constructor in order to integrate the additional field “documentPath”. Here, Kepler gave me a thorough explanation about “constructor overloading”, that was very kind of him! Apart from that I did a couple of pull requests on Thursday for Victor, Roxane and Jean-Luc.

This week, I finally hadn’t the time to extend a lot our test suite. Next week I will try to create more tests (probably using the interface created by Kepler) to improve our code coverage.


### Jean-Luc 
* * *



### Kepler
* * *


### Mark
* * *

This week I moved from modeling the Workouts to implementing the Workout activity (front-end). It is now functional but I still have to write the tests for this part of the code.

My time estimates were not very realistic, because I ran into a lot of problems with linking the XMLs with the Java code.

Next week, I am planning on writing tests and enriching the Workouts. 

### Roxane
* * *
This week I have two task, add a description page for the activity in the unregistered part. Jean-Luc update the layout for the description page, so we discuss together for merge our code. But I have permission problem with my code, and firebase error with cirrus, and Jean-Luc have also firebase error, so we can't merge for the moment.
My second task is add a feature for see the list of registered activities. So I have add a link for this page in the menu, but I have also the firebase error.

I spend a lot of time for trying understand the permission error, I will ask my team during the stand up meeting some help. 

Next week I will continue to work in the list of activities.

### Victor  (Scrum master)
* * *



### Overall team
* * *
On Friday morning, right after the end of the meeting for sprint 8 with the TAs, Roxane, Anthony and Jean-Luc made an extra meeting to fix the issue related to Firebase version inducing our merges to fail.