## Summary for week 6
 * * *


### Anthony
 * * *
This week I implemented a basic chat backend with Firebase Realtime Database based on online tutorials that I watched and read. By the end of the week I will have implemented a fully working chat for our app.

Next week, during the holiday (if not before), I will polish the chat and, for instance, ensure that each activity has its own chat.

This week I begun to make regular commits as soon as I did some progress in my branch. This is a trend that I will keep for the weeks to come. I will also try to make constructive pull request reviews by focusing on the work done by people implementing similar features to mine (e.g. currently: Roxane).

During the Easter holidays, I did two additional meetings with Jean-Luc and Roxane on the 4th and 6th of April to work together, exchange information and create a test for the chat. I did two useful pull request reviews (on the 7th of April for JL (Navigation Drawer in MainActivity) and on the 10th of April for Victor (map fragment and sport activity selection directly on the map))


### Jean-Luc
* * *

This week, due to  some midterm in other courses, I didn't make as much progress as I would have liked. However, I was still able to implement the participant limit for an activity so that it would be effective.

For the holidays, I will finish some test on this part and work on the main activity to have a sidenav bar and a more user friendly interface. 
I will also take the opportunity to focus on some reviews to make them useful.



### Kepler (Scrum master)
 * * *
This week I kept working on the GPS recording activity, mainly reviewing the code I had already written to try and make it more modular, and trying to find ways to test it properly.

This has proved harder than anticipated, as running the tests on Cirrus and on the emulator does not yield the same results. Testing has unfortunately taken up most of the time I had allocated this week, but attempting many different methods may save me time in the future.

Next week, I hope to finalize this activity to be able to integrate the feature into our app.


### Mark
* * *

This week, due to the heavy workload with some other courses, I couldn't work on a different part of the app as I anticipated in the last Sprint. Nevertheless, I was able to polish my code for the distance calculation and cover interesting edge cases in my test suite. Hopefully, this will allow for a smoother integration of these features in the end product.

Next week, I am hoping that I will take the workload of other courses into account and provide more accurate time estimates.


### Roxane
* * *
This week, I still work in the chat. I read some documentation for understand who get messages and test the chat. I try some in my local branch.

I had a lot of work this week, because of the other class. So I will work for finish the chat with Anthony during the holiday.


### Victor
* * *
This week, I've worked on letting the organizer choose the location of his activity directly by clicking on the map. This is now possible when accessing the map, with the requirment of being logged in, or also by using a newly added button in the fragment for the activity creation. For the moment, the intent doesn't save the text of the fields, which is cumbersome, but I intend to resolve this problem during the holidays. The problem is that my implementations uses a lot of different intents that made some tests failed, and I still have to figure out why. I also found a few problems that I wanted to report, and that could be interesting to work on for the weeks to come, such as the fact that the description is not updated in the activity details fragment, or that the list of activities is not always displayed when the user is not logged in. I also thought about changing the Home screen layout when the user is already logged in, since quitting the app doesn't log him out, and it doesn't make sense to let the logged user have access to a login fragment.

For the holidays, I intend to resolve the different problems that I stated above. Then, for the next week, I'll be able to work on the location of the user being updated in real-time, and maybe also start working on the cache.


### Overall team
* * *
At the very beginning of this sprint, Jean-Luc, Roxane and Anthony took the time to move all the sprint summaries in the repo wiki to facilitate the editing process and to avoid having to create a new branch each time to integrate our Markdown with our main branch. At the end of week 6 (sprint 4), Jean-Luc, Roxane and Anthony made additional meetings to share their progress on the chat (backend + UI) and resolve testing issues on Cirrus CI.

Due to many of us having midterms and project deadlines, we did not make as much progress as we had in previous weeks, but nonetheless held
a meeting on Tuesday to keep the team up-to-date. In the end, despite our efforts, we were unable to make much progress this sprint and decided to extend it into next week.


### Additional work done during the Easter holidays
* * *
During our week off, we had several meetings to update and collaborate on tests that didn't pass (among others of the screen size of the emulator used by Cirrus). Jean-Luc, Roxane and Anthony met for example on the 4th and the 6th of April and Victor also met Jean-Luc regularly during the week to exchange information about the map fragment.