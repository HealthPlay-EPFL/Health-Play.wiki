# Summary for sprint 10
## Albin (Scrum Master)
Using the database was harder than what I thought. In order to make it work I have modified it. The layout modification and communication beween the activities was relatively easy. However my test where failling on cirrus but where functionning locally si I've commented them. 

## Antoine R.
This week I fixed some visual bugs in the Planthunt game as well as added a lot of tests to both the navigation and the database connection. The tests took longer than expected since Cirrus was not very kind with me but after 2 reruns it decided to work. Next week, I will fix some bugs appearing when the user doesn't play the game as intended as well as help with the visuals of the overall app.

## Ozan
This week, everything went pretty smoothly. I learned to use RecyclerView to create the list of products. I encountered some problems when needing to display the products because apparently we cannot do networking on the main thread, so I had to create threads which was a bit painful to solve. For the next two weeks, I'll try to fix some bugs present in the code, try to augment coverage. I will also try to add health points based on the products that the user enters.

## Antoine M.
This week, I spent lot of time to simulate click on a button navigation to testing the fragments. Frag Home crash each time I want to test the sign out and delete account, and I can't testing Frag Home because I can't simulate a click on the case of the calendar view. The next week, I will make more test and recreate and fix Frag home and I will add the possibility to see the profile in offline mode. Many test crashed on Cirrus and not on my computer (java.lang.IllegalArgumentException: Provided camera selector unable to resolve a camera for the given use case
	at androidx.camera.lifecycle.ProcessCameraProvider.bindToLifecycle(ProcessCameraProvider.java:470)). It's incomprehensible because on the fragment there is not a camera.

## Etienne
This week I created a monthly version of the leaderboard, the hardest part was to create as few new methods as possible and to synchronize the two leaderboards and the user profile. I also created two timers for the leaderboards, one that displays the time left until the next month and one that displays the time left until the next day.

## Baptiste
This week I worked on a chat system between friends. I planned 7hours because I knew I could use some API or some already done code, which I did. But I had to adapt it to the app, fix some features that wasn't working, and I had to test the classes. Overall, I spent more than expected  because of tests and permissions, and I couldn't obtain 100% coverage on every classes, which is something I will work on next sprint.

## Overall team
This week, the team worked well. We did our usual scrum meetings on tuesday and thursday and merged at the right time.