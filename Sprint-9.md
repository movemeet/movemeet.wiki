## Summary for week 9
 * * *


### Anthony
* * *
First of all, we tried with Roxane and Jean-Luc on Friday 23rd of April to fix the issue related to Firebase version inducing our merges to fail at the end of sprint 8. But that was without any success… This error seems to persist and we are not sure how to fix it. Apart from that, my job during this week was to make sure that the list of participants was synchronized with Firebase Firestore. Additionally, I also implemented the fact that the organizer of an activity is automatically registered to his activity when he creates it. I also cleaned and improved the stability of the user account deletion from ProfileActivity. Apart from that I created a new test including an image picker and cleaned (among others with “Optimize Imports” and “Reformat Code”) and documented my code (e.g. classes such as: FirebaseInteraction, MessageAdapter, MessageViewHolder, etc.).

On Wednesday, I questioned Kepler about the Activity class for modifying its constructor in order to integrate the additional field “documentPath”. Here, Kepler gave me a thorough explanation about “constructor overloading”, that was very kind of him! Apart from that I did a couple of pull requests on Thursday for Victor, Roxane and Jean-Luc.

This week my time estimate was pretty correct and I was able to complete all my tasks. Next week I will either continue to add functionalities to our chat or to focus on the local cache feature. Additionally, I will check what tests need to be made to further improve our code coverage.


### Jean-Luc 
* * *
This week I worked on improving our graphic design for the activity descriptions page.

I thought it would be quite fast but there were many subtleties in the layout that slowed me down. So I spent a lot more time than expected and it filled my week. Moreover, I discovered during my tests some bugs in the graphical behaviors of the application that make it not a standard android application. So I started to solve them and next week, I'll probably continue to solve them to make our application look as close as possible to a native android application.

### Kepler
***
This week, I began rewriting the parts of our app that used Firebase, so that they would access the backend through the generic interface I created last week. 

One of the main purposes of this rewrite was to have Firebase-independent tests, i.e. be able to mock the backend such that we did not interact with our actual database during testing. For this reason, I had to also adapt tests. However, I made little progress as I encountered several problems related to the structure of our code itself. Some of our accesses to the backend are not visible outside of the function calls and therefore being able to mock the instance. I would say that I underestimated the amount of time it would take to fix this issue.

Due to problems that were highlighted by the code review, we have decided that I would keep going in the direction of rewriting old backend code and adapting old tests, since I am familiar with both Firebase and the new interface. 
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
This week I worked on making the location update in real time. I already started working on that last week, but it wasn't really functionnal, especially in the way the user's location was handled by the app. I also had to refactor the location fetcher code, to make it commun to the main map fragment, the mini map fragment and the gps recording activity. I added a few tests that made the coverage go a bit higher, and I still intend to add some tonight, and try to reach the 80%, but I still have a hard time testing the map. I've also started working on the cache for the activities pictures, and I have already a good idea on how I'm going to do it, but it doesn't really work yet.
According the Dorian's review of our code, I tried to add some modularity, and I added javadoc and useful comments in my classes. 

Next week, I intend to finish the cache, and add some tests.

### Overall team
* * *
On Friday morning, right after the end of the meeting for sprint 8 with the TAs, Roxane, Anthony and Jean-Luc made an extra meeting to fix the issue related to Firebase version inducing our merges to fail.
Apart from that, we had two stand up meetings as usual, on Tuesday and Thursday evening, and it went well. Everyone shared their updates, and were able to make a good progress, in a fitting amount of time (the meetings didn't last more than 20 minutes). On top of that, we extended those meetings to help each other with some problems that we could have. And, like every thursday evening, we compare our codes to review the pull requests and merge everything together, while staying in a zoom session to discuss different questions that we could have, as it's easier for us to work together "in live".
This week, we faced a huge problem that blocked many of us from merging our code: "java.lang.RuntimeException: Uncaught exception in Firebase Database runloop (19.7.0). If you are not already on the latest version of the Firebase SDKs, try updating your dependencies."
We obviously tried to manually change the version in the build.gradle and manifest, but it didn't work for many of us. Some of us managed to make this pass without changing anything, which let us think that this error might come from Firebase, or the way Cirrus handles Firebase, rather than our code.

We also discussed with the team on how we were going to apply the requested changes. First of all, everyone will have to change the names of the attributes in their classes to fit the convention, and will have to add javadoc and useful comments in their classes. About the abstraction, most of the changes are about the way we use Firebase. Kepler has worked on an interface for Firebase last week, but we didn't have the time to refactor all our code to use it properly, and it was Kepler's work for this week. The amount of refactoring to do is huge, and it would take much more than one week to do, especially since some parts of our codes seem a bit tricky to "abstract" with the interface. We are still wondering if this wouldn't be too much of a sacrifice to spend all that time in refactoring all our codebase, rather than focusing on our goals for the end of the semester. We intend to discuss further details tomorrow, after the weekly meeting.