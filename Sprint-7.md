## Summary for week 7
 * * *

### Roxane
* * *
This week I fix some problem/bug in the description of the activity and the creation of the activity. I also work on the chat, for add profile picture in messages.

The time estimate was good. I have to work with Firebase, it was the first time so I took some time for understand and Anthony help me.

For next week I hope the chat will be completely done. 

### Jean-Luc 
* * *


### Victor
* * *
This week I've worked on two things. Firstly, try to optimize how the activities are fetched from the database. It is useless to always fetch all activities everytime the user launches the map fragment. Now, he will only fetch all the activities when he starts the app. When he goes on the map, a new method "updateListActivities" will compare the size of the local activities list and the database to fetch only the newly added activities. To achieve this, I had to add an attribute "createdAt" to the activity class, so that we could order the database by their date of creation. 
Secondly, I've started working on the cache. This took longer than expected because I had to understand how to handle multiple permissions at the same time (i.e when the user launches the app). I also had to figure how to check if internet is connected, in a way to retrieve activities from cache instead of doing it from the database. 
I also added a few sports.

I didn't manage to make the cache fully work, mainly because it was more complicated than I thought so, and also because I faced many different problems that I first wanted to resolve before continuing. I intend to finish that next week.

### Kepler
This week, I was tasked with making sure activities created during tests were deleted afterwards, since they were clogging up the database up to now. I was also charged with attaching the GPS recording data to a specific running activity in the backend, such that it could be displayed later as part of that activity's description.

Unfortunately, as I was working on the first task, many problems arose when attempting to run previously functioning tests locally. Several of these issues were due to improper handling of authentification and other persistent states when running the tests, meaning that we were not starting from a blank state for every test class when run in sequence. Therefore, my time this week was dedicated to finding these situation and refactoring test code to make it more robust.

Next week, I will accomplish the second task, and review some old tests to make sure they do not rely on feeble assumptions.
* * *

### Mark
* * *


### Anthony
* * *


### Overall team
* * *

