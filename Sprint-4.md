# Summary for Sprint 4

## Albin (Scrum Master)

I've implemented the pose detection camera however I need to change the layout and the parameters to optimise the results. Next week I want to test this part of the code.

## Ozan
I implemented what I needed to do and I did it faster than what I planned so to compensate I tried to increase the test coverage for other parts of the code. However, I was still unable to test activities that have dependencies and I am unable to extract those or to try and mock them. For next week, I'll try to improve the coverage more and try to understand how to do those tests.

## Baptiste
Overall my week went well, I spent the expected time on my part and achieved my goal. 
I however still struggle on tests, because I have to check if the correct String is printed depending on the status of the user (loged in/no stats at all/ no stats for this day), and login in and login out is pretty buggy when 2 tests are using them.

## Antoine R.
I implemented the ability to take a picture from the app and store it both in the app files and in the Firebase storage. The link to the image in the Storage is then used to connect to the Plantnet Api and identify the plant. It went fairly well except for testing the camera result which took longer than expected. I need to link it to the actual user profile next week as well as make it work offline.

## Antoine M.
I spent a lot of time to read the database and parse it to use this data for my graph and I finished the link with the graph and the database. I have problems with test and I wanted make another tests on another classes for the test coverage and I haven't time for it.

## Etienne
I did a lot of research on how to use Mockito to simulate the database. I also had to split the User class into two new classes to make it testable. I encountered a lot of unexpected behaviours due to the fact that interacting with Firebase requires the use of chain of method calls as well as lambdas.

## Overall team

This week has been successful for most of the team. However some part of the cide have poor code coverage and will need intensive testing. That why the big objective of next week is to test these part of the code.