# Summary for Sprint 6

## Antoine R. (Scrum Master)
This week I fixed some tests that were not recognized by CodeClimate. I created the lobby system in the database and made a basic Host lobby screen. Finally I quickly designed the basic UI for the entire Planthunt game which I will start implementing next week. It took longer than expected to fix and create tests but the lobby part went pretty smoothly.

## Albin
I've been able to build my previous code. I've added the multiple pose detection. And I've added the test required for the authentification of the user. Everything went pretty smoothly except the building part with Cirus CI where I have used a lot of very obscure technics from stack overflow that doesn't concretly change the code of the app so that it build. 

## Ozan
I used a different API than Antoine. I had a lot of trouble first to make the API work. I spent a lot of time to try and find why it was not working and turns out that Android Emulator API 32 was the problem, so I switched my Emulator to API 30 and it worked. However, I encountered another problem where the tests about the camera fail to launch on the CI although they work locally or on a real Android device, so I had to comment out those tests for the moment being as I cannot find any suitable solutions, not even on the Internet. For next week, I'll try to implement more features about the products that someone can scan. 

## Baptiste
This week, I created a friend list connected to firebase, and that enables the user to add and remove friends. Right now, it is using User.id because most user don't have username or there are some duplicates. 
Overall, I spent the good amount of time of the task !
I had some trouble with ListAdapters, but I figured it out by creating a custom one 

## Antoine M.
This week, I created a cache to save the stats, to see the stats in the graph, and in the calendar when the user is offline. There is Firebase Persistence but I needed the id of the user and when he is offline, I can't have his id, so I create the text file in json for the cache. The next week I will redisign the activity into fragment, resize the element for different size of the screen, add new value in the cache for the profile.

## Etienne
My first idea was to let the user crop the image before saving it as a profile picture, but the library did not really work on java 8 so i gave on that idea. I had to find a library to be able to lad an image into an ImageView using a url, the first one i tried did not work.
Using firebase to store the image and associate the url with the user was not the hardest part. 

## Overall team

In general, things went fine for the team this week, some had build problems with Cirrus CI but everyone managed to get his job done.