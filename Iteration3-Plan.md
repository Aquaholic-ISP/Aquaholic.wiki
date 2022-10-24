## Goal
The goal of this iteration is to create the set up that allows authenticated user to setup the schedule the amount of water to drink in a hour and progress page to illustrated the progress bar of amount of water that user has been consumed during the day and the schedule table showing time and amount of water to drink per hour.

## Features
1. Create a setup page that receives wake up and sleep time. The wake up and sleep time will be used to calculate the total hours that they are awake. Then, use that total awake hours to calculate the amount of water users should drink per hour. 

2. After user generate a new schedule in the setup page, they will be brought to the progress page where they can see how much water has been consumed during the day. The progress page has a bar chart and the table showing the amount of water and time to drink.

3. Users will be notified to drink water via Line according to the schedule in the progress page.

## Milestone
* Users get notifications according to their schedule created from information received from the setup page.



## Acceptance Criteria
1. Setup page receives input from user and can correctly calculate the amount of water that user should drink per hour.
2. When user set up their schedule, they will be brought to the progress page.
3. User get the notification to drink water according to schedule via Line.
4. The code passes all unit tests.
5. All code is worked in ```iteration3``` branch and merged into ```main```.