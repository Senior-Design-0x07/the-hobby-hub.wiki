# Spring Term - Week 3 - Status Report
**Team:** 0x07 <br>
**Members:** Draven Schilling, Andrew Iliescu, Declan Bruce, Rock Boynton, Anthony Bartman <br>
# Executive Summary:
This week we have made great strides in integrating all of the components and their functionality so that they can all work in harmony. We have made solid progress on the pin manager and on the website user interface. We are looking to wrap up the prototype at the end of week 3 so that we can demonstrate its complete functionality from A-Z and have it go through each process mimicking how a user would utilize the board. 

# Status Update: 
### Completed Milestones:
* Finished transfer and remove functionality for the command line utility
* Add debug and restart functionality to the command line utility
* Create PR for command line utility. Hopefully wrapped up and merged by next week
* Continued permission testing for Dev User
* POST request is created for the wifi page to link to the backend. Further testing is required
* Integration with front and backend pin manager. A few conferences with this as well since there is a lot of coordination needed
* Added pin manager log to track history
* Fix some of the pin manager issues that were present in the demo
### Current Milestones:
* Cross feature integration overall; make sure individual parts work together as a system (our latest demo attempts helped us realize some of these issues)
* Add logging functionality to the back end library
* Finish development of program manager and pin manager web pages
* Successfully link wifi backend script with front end interface
### Actual/Estimated Effort
* The week we got a PR for the command line utility completed. We’re a little behind on the pin manager since we also initially wanted a PR for that this week; but hopefully the following week we’ll have it done.There is still more work to be done on the web site. A lot of the background knowledge has been completed but now we need to actually finish linking the pages to the back end.
### Individual Contributions
* Draven: Worked on finishing the command line script. The last features to remove, transfer, and restart programs have been completed. A PR is out and awaiting review before merging hopefully in a few days. (Actual: ~8hrs, Estimated: ~8hrs)
* Declan: Spent time going off of Anthony’s frontend HTTP service and existing backend python code used for reading pin manager JSON files in order to read a regular text file of running programs. Still need to make it so that individual programs can start and stop via api calls to certain scripts, again similar to what Anthony is already doing with Rock and the pin manager  (Actual: ~4hrs, Estimated: ~5hrs)
* Andy: Worked on reading and displaying text files with information of the scanned wifi networks in range of the board. Also, worked on setting up a post request so that a user can enter their SSID and password without having to touch the terminal. (Actual: ~6hrs, Estimated: ~5hrs)
* Anthony: Continued working with Rock to understand and finish the pin manager page and its functionality from backend and frontend.  Can run most of his scripts through a RESTful api call, just need to complete all functionality. Removed and fixed all github branch related issues and removed a few dead branches from our hobby-hub repo. Will continue finishing our project the next few weeks. Still hoping the wifi page and program manager page will have some progress and be almost completely finished by the end of week 3.(Actual: ~7hrs, Estimated: ~8hrs)
* Rock: Made a lot of progress with the pin manager. The functionality that failed for the demo is now working. I needed to fix the package installation and fix the import statement in the source file. I also added a new feature to update a pin with a different physical value that the user can specify and removed deprecated code. I then added logging to a log file giving helpful messages to aid in debugging or just to help be more clear as to what is going on. I submitted a PR containing those changes and additions. (Actual: ~12hrs, Estimated: ~10hrs)

# Discussion
Continuing off of last week’s work, this week we have sought to continue integrating our remaining features such as the pin manager as extensively as we can. Pull requests are available for review this week for both the pin manager and our command line script. <br><br>
Draven and Rock have been primarily working on finalizing key features like the command line utility and pin manager directly, making sure they have all of the functionality we find necessary. Anthony has been working with Rock to manage integration of the pin manager as Rock expands on how the pin manager works. The remaining members of the teams have been focused on web integration between the frontend and backend through reading regular text files and using RESTful api calls to run scripts. <br><br>
In the couple of weeks of work time we have left, we will be finishing any remaining web-related integration like the program manager page while polishing key features like the pin manager and command line script. Furthermore, going off of our spring goals for this term, we will look to expand upon logging helpful messages to help with users debugging and soon demonstrate each of our features working together as one system. Overall, we are looking forward to having all of our current features behaving properly so we can produce a clean final presentation for the end of spring term.
# Plan Update
Our current plan update is that each team member will finish the core functionalities of our project by the end of week 3 at the very latest. This will be a challenge, but this is the deadlines we have set for our senior design project. We fixed all of our Git problems by being able to have updated code in a branch in order to allow the web branches to communicate with backend pin manager scripts more easily. Also, pushed the latest web backend code to master in order to reduce merge conflicts in the future. Once we finish some more core functionalities with the frontend UI, we will then begin working on some of our stretch goals relating to our project.
# Conclusion 
As week 3 of the spring term approaches, the team will begin to finish and polish core features before the hard deadlines we have set for ourselves. The web team will ideally finish all frontend functionality by the end of week 3 by finishing up the wifi page, program manager page, and the pin manager page. The backend program manager and pin manager code will be focusing on finishing that core functionality of our project by the end of the third week of the spring term. After completing the core functionalities by the end of week 3, the team will be continuing to work on our stretch goals and polishing our core functionalities.