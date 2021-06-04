## Summary for week 14
* * *


### Anthony
* * *
During this week I did as usual a few PR reviews as for instance for Victor’s one about the local cache feature on Thursday. In addition, towards the end of the week, (as most of us) I performed a decent amount of PR reviews at the time we had to merge everything that could be constructive for our final submission and for the demo branch used for the Battle of the Apps.

Regarding my self-imposed tasks for this final sprint, I tried indeed to implement a few important remaining corner cases. I spent above all quite a lot of time on the “delete account” feature to make sure the user is properly deleted from the system (i.e. the activities organized by the user are deleted (along with their corresponding chats), the user is unregistered from the activities he registered to, the user data and his profile pictures are deleted and, finally, the user is deleted from Firebase Authentication). It should be noted here that sometimes, if the user hasn’t login for some time, the delete account feature will display a toast message indicating that the user has to sign in again before being able to properly delete his account from Firebase Authentication (i.e. he has to logout and then sign in again before pressing again the “Delete Account” button in EditProfileActivity). This is due to a built-in security check implemented in the Firebase service. If we had more time, we could have implemented a pop-up window prompting the user to re-enter his credentials directly at the moment he presses the “Delete Account” button. Instead, the alternative we found (in case the user hasn’t logged in for a long time) was to pop out a toast message indicating to the user that he has to login again to make sure he can finish deleting his account.

Apart from that, as recommended by Dorian, I tried to implement the “onFailure” listener directly in the “get” method of StorageImageManager to avoid the StorageException message we get in the Logcat each time a picture we try to retrieve doesn’t exist in Firebase Storage. Unfortunately, even this way, the red StorageException message still appears and can’t be properly “hidden” (i.e. handled).

I also investigated the possibility to implement Firebase Realtime Database abstraction for the temporary image message (spinning wheel) we set in the chat as the image we want to send is being uploaded. This is a tricky part and I didn’t want to break our app when we were so close to finishing the project. I hence finally decided to leave this aside. Recalling the fact that we implemented Firebase Firestore, Firebase Realtime Database and Firebase Storage abstractions, this part with the “temporary image message” in ChatActivity is normally the only part that is not abstracted in our app (apart from Firebase Authentication that we have chosen not to abstract at all).

Finally, I also tried to improve slightly our test coverage with ChatActivitySendImageTest (+2.5%) and additional tests for ActivityDescriptionActivity (ActivityDescriptionActivityRegisterToActivityTest and ActivityDescriptionActivityUnregisterFromActivityTest) (+0.7%).

My time estimate for this week was reasonably correct (not counting the time spent to make the Battle of the Apps video and finalizing our submission). However, to implement a better “delete account” feature including a re-authentication pop-up window, more time would have been required. This is left as future work like the rest of the stories in our product backlog. Next week, I think I'll start studying for my exams and will take my distance from our movemeet app.

Finally, I want again to thank the SDP staff and Prof. Candea for allowing me to place this awesome project in my study plan! Thanks to this app development project, not only was I able to improve my knowledge of Java and programming in general, but I was also able to learn a lot of things about team management and Scrum methodology. I will definitely reuse those practices in the future for other EPFL projects of course, but also in my professional career! On top of that this project has been extremely valuable since it allowed me to meet (unfortunately only virtually for the moment) incredible new friends with whom I definitely want to stay in touch!



### Jean-Luc
* * *
This week was dedicated to finish the app for the final render and make the video for the battle of the app. Everyone worked a lot at the same time for this in zoom. This course is quite challenging but is really fun and allows us to learn the scrum methods that will be really useful for project management. The team discovered itself as we went along and the whole team was really cool. Despite the fact that the semester was entirely online, it allowed me to meet new friends with whom I hope to share a real non-virtual moment soon.

### Kepler (Scrum master)
* * *



### Mark
* * *
This week I finalized my work on the Workout feature.

I ran into a lot of bugs and merge conflicts, but luckily I was able to submit my work and have it approved.

Working on the SDP project has been a valuable experience: I learned a lot and working with my team was a pleasure.


### Roxane
* * *
This week I create a splash screen for the battle of the app. I also clean the code and refactor the code with the good format.
I enjoyed this course and I learned a lot. The team was really nice, I meet new friends and I hope we will see each other soon !

### Victor 
* * *

This week, I've been working on optimizing the way the activities are updated on the map. Before, all activities were fetched again, and the markers were replaced, everytime the map is refreshed. Obviously, this doesn't scale at all when there are a lot of activities to display, and creates unecessary traffic. The way I optimized it was by setting a snpashot listener on every activity doc when fetching the activities for the first time. This way, when the doc is updated in the database, the listener is notified. This listener, when notified, retreives the marker corresponding to the activity (in a hashamp), and replace a ney marker with a tag containing the updated version of the activity. This way, the map changes only when an activity is updated, and only one marker is modified. I also added some permission checks when accessing the image gallery. Finally, I did a rereading of the code, to make sure everything looked consistent, and removed every useless comments and TODO. I also started discuss with the others how we were going to handle the presentation for the battle of the apps.

Overall, It has been a nice experience, I made new friends and I'm proud of the result we have that, in my opinion, looks really good.

### Overall team
* * *
