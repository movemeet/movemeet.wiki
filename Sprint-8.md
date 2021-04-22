## Summary for week 7
 * * *


### Anthony
* * *
This week, I modified the code of ChatActivity to ensure that users have to be registered to the sport activity in order to access its chat. I noticed by the way that our registering feature isn’t working and that the participants are not synced with Firebase. This could be a task for next week. Apart from that, I also implemented the possibility for the user to permanently delete his account and data in UserProfile (i.e. by removing Firebase Authentification, Firebase Firestore and Firebase Storage data). Then I also repaired the fact that the organizerName was not appearing properly in ActivityDescriptionActivity (so far, we had only the organizerId). Finally, I also added the feature of being able (for the organizer) to select a header picture for the created activity (which is then stored on Firebase Firestore). This is a feature we will then be able to use to implement our local cache (by caching those activity header pictures).

I did one useful PR review on Tuesday for Victor (Feature/activities updater optimized) and two another little ones on Thursday for Jean-Luc and then Kepler (among others to explain to Victor, from my experience, the kind of error we can get when trying to fetch a file corresponding to a path that doesn’t exist in Firebase).

As I imposed myself, I wanted to begin to code earlier on, but again this was not possible due to time constraints imposed by the deadlines of my other courses and projects. I will try my best to begin to code earlier on during the sprint in the future, but at least what I do now is that I begin to think about how to resolve my sprint tasks right at the beginning of the sprint. Again, I underestimated the time taken to write tests. Next week, I will take smaller (or less tasks) and really try to focus on testing.


### Jean-Luc 
* * *


### Kepler
This week, at the urging of a TA, I began to implement a generic interface to communicate with a backend service, along with a concrete implementation for Firebase interaction.

I managed to implement the interface for both the Firestore and Realtime Database, but have yet to start replacing our old code with the new one. 

Next week, I will start replacing the old code with the new one, and will have to ask my team members about how the messaging system works in Realtime Database.
* * *
### Mark
* * *

This week, I have moved to working on a different part of the codebase: the Workouts. I have started by modeling the main classes corresponding to this feature and have already begun by implementing some of the most basic features.

Next week, I hope to discuss my ideas with my teammates and working on the graphical aspects of this feature.


### Roxane (Scrum master)
* * *
This week, I work in the main page for unregistered user, and the profile image of user in chat. I also have to add organizer name in activity description, but Anthony need this feature for his task, so he did it.

I am not really comfortable with Firebase, because I do a lot of front end, so I spend a lot of time in little error, so I have to learn more how to use Firebase.

Next time I will finish the profile image and add some tests.

### Victor
* * *


### Overall team
* * *
We make a stand up meeting on Monday, we explain our task and we discussed to find out how to resolve an error in the main branch.
We also plan a meeting Thursday evening for make the scrum board and help those who have problems to merge.
