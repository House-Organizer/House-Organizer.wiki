## Ana-Maria
This week I had 2 tasks: fixing task-list related bugs and in general wrapping up this part of the app; things went really well, but I ended up working more than expected because I forgot some issues existed (like deleting task lists when a household is deleted). I didn't have much time to work on my second task, the offline mode, because I prioritized other projects over SDP. I wrote some tests, but currently they're failing on the CI. All in all, I'm a little disappointed I was not able to improve the offline mode (even though I will have merged last sprint's PR), but I don't regret giving SDP a lower priority this week. In the future, I want to organize my time a little better so that I can merge meaningful work for all my sprint tasks.

## Florian
This week I had to implement the automatic house selection using the current user gps position. It took me some time to figure out how to request the user permission but finally it worked and now the house selected when booting the app is the closest to your location. My main difficulty came for the testing. I could not figure out how to simulate fake locations on the CI so a part of my code stays untested for now.

## Luca (Scrum Master)
My main task ended up taking me twice as long because I never worked with the camera on android and had to follow multiple tutorials as well as read documentation in order to get the functionality required working. The other task went fine a expected and fit my estimate. I spent time trying to figure out how one tests camera processing functions but did not manage to find anything. As I already spent more than twice the time that I should for a week, I asked Thibaud to investigate as his task fell short of time estimates.

## Maxime
This week I had to implement the expense part of the billsharer, it went pretty well, didn't have too many issues.

## Sandra
My main task this sprint was to fix the tests. Previously, we had to re-run the tests multiple times for them to pass. The problem was that tasks related to firebase might take too long sometimes making the tests fail, luckily Espresso provides a class called IdlingResource for these cases. 
This task end up taking more time than expected as I had to re-run the tests several times to make sure the bugs were fixed (about 20' per run).

For next sprint I will continue working on the tests and remove all the thread.sleep in the code so that it is more reliable.

## Thibaud
I had a pretty unproductive sprint this time, my 7 hours task ended up being really easy to implement and didnt require much research so I finished it in about 3h, I then tried to help around or ask for tasks I could take on. I ended up helping Luca with testing the other part of the QR code invitation, but got blocked and barely progressed with it, I wrote a post on the forum to see if anyone can help for when I get back to it. 

In hindsight I should follow my instinct more when it comes to estimating tasks (my task taking 7 hours was suggested by Luca if I remember correctly, I had planned around 3 to 4 hours for it). 

Hopefully my lack of code written doesnt impact my weekly grade too badly, as I actively searched for more work and simply misestimated my task length, I am not sure what I could do better about it if it ever happens again.

## Overall team
This sprint went fine overall. We had no problems cooperating and no conflicts between our work. We planned next week on thursday as usual and are trying to wrap things up as the end of the semester is coming. This "destabilization" sprint did not impact us that much if you don't count the extra 8 hours poured into the demanded task.