# Summary for Sprint 9

## Ozan (Scrum Master)
This week, I was able to implement everything that I needed to. However, with the team's approval, I changed the time I gave to my tasks, because I found out that it would be better to have a better layout for adding firends than just planly adding them in the background without asking the user. For next week, I will try to make a list of porducts that user entered in their profile. Note that I did not change the expected time for my tasks for this week, I left the ones I chose at the beginning of the spring. But issues #194 stayed the same, #196 increased from 1h to 4h to make better visuals and #180 decreased by 2 hours to spend more time on the QR code scanning part.

## Antoine M.
This week, I implemented the possibility for the user to switch the app's language. It took longer because I have the unexpected bug with the theme. I remark that the many tests on the fragment use a fragmentScenario which launch in container the fragment and this fragment is not associated with the activity and when we launch these test, it can fail in the random way because we use attribute definied in the theme and a theme is associated with a activity. The next week I make many functional test for the fragment.

## Antoine R.
This week I implemented the first working version of the Planthunt game. It took longer than expected since testing a multiplayer game on a single device is challenging. I cleaned up my Firebase lobby system which is now more condensed and should be more fitting to add new requirements such as deleting the lobby when host left for example. Next week, I am planning on writing tests for this week's code as well as fix many bugs that would appear if the user messes up with the back button while in the game.
 
## Albin
This week I've implement the winner recognition it went well. However it requiered a lot of testing in order to know what works the best.  The model initially doesn't contains the hand recognition so i've added the hand to the model in order to get a better accuracy.
 
## Baptiste
This week I worked on the QRCode generator and the display of actual usernames in the friend list. Overall it went well, I had some unexpected bugs that I had to fix due to displaying usernames but keeping userID as the friend main attribute. 
I did manage well my time since 1 task was shorter and 1 longer than expected.
## Etienne
This week I had to change the way I store the leader board in the database so that I can represent users with their username and not their ID, but also to remove a bug where firebase considers a board whose keys are all integers as an Arraylist. I also added some unit tests for the backend (Database class), I had to do a lot of mocking with mockito. 

## Overall team
This week, the team worked well. We did our usual scrum meetings on tuesday and thursday. We could still try to do the merging a little bit earlier.