# Spring Term - Week 2 - Status Report
**Team:** 0x07 <br>
**Members:** Draven Schilling, Andrew Iliescu, Declan Bruce, Rock Boynton, Anthony Bartman <br>
# Executive Summary:
Now that a large portion of the basic functionality is implemented and tested separately, we need to begin to merge everything together and make sure everything continues to work as expected once it is integrated. Most of the backend work is completed and it is now a matter of merging that with the front end features that are going to be controlling the back end for the user. Since a majority of the functionality is completed we are now in the testing stages to ensure that everything holds up and works the way it is envisioned.

# Status Update: 
### Completed Milestones:
* Finished transfer and remove functionality for the command line utility
* Update program manager to be able to append an additional program rather than only being able to kick off a batch once
* Adjust internal structure and configuration which monitors running programs
* Permission testing for Dev User
* Learned how to use HTTP Post with Flutter in order to send data back to the board
* Connected web pages such that you may navigate between them (program manager, pin manager, wifi setup)
* Formalized development structure for each of the pages on GitHub
### Current Milestones:
* Finish updating back end pin manager code. Add functionality for more pin types
* Finish command line utility debug functionality. This will allow the user to test their programs and stage them for the program manager to pickup
* Cross feature integration overall; make sure individual parts work together as a system (our latest demo attempts helped us realize some of these issues)
* Add logging functionality to the back end library
* Finish development of program manager and pin manager web pages
* Successfully link wifi backend script with front end interface
### Actual/Estimated Effort
* Overall, this week has been a wrap up week. We expected this week and next to mostly consume finishing our individual contributions and working on integrating them into associated master branches on GitHub. Preferably, it would have been better to have something PR’ed into master at this point however strong progress towards ending each of the subsystems has been accomplished.
### Individual Contributions
* Draven: Worked on finishing the command line script. Some modifications to the program manager was required. Added functionality for staging new programs and removing already staged programs. Some final touches required for debugging mode then the utility should be complete. (Actual: ~8hrs, Estimated: ~8hrs)
* Declan: Still connecting front end program manager web page components with associated back end functions. This is one of the last steps needed to be complete for our web side so that testing of the system as a whole may take place (Actual: ~3hrs , Estimated: ~4hrs)
* Andy: Worked on finishing up one of the webpages and configuring the post request to work so that a user can connect to their internet via the web services as opposed to the terminal. (Actual: ~4hrs, Estimated: ~5hrs)
* Anthony: Finished how to perform a HTTP POST request to our backend with flask as well as fixed our GitHub branch issues we had trying to demo.  Will be continually working with Rock to perform HTTP POST requests to edit the real pin_mapping json file this week to continue polishing our project during quarter 3. Next steps for the pin manager page is to have full functionality. Hoping the wifi page and program manager page will have some progress and be almost completely finished by the end of week 3.(Actual: ~6hrs, Estimated: ~8hrs)
* Rock: Working on integrating the pin manager functionality with the frontend and fixing what broke when preparing for demo. When that is complete, I will need to create a pull request to merge it into the master branch. (Actual: ~3hrs, Estimated: ~5hrs)

# Discussion
We have begun working on getting out the kinks that showed up when putting together our demo for the Winter presentation. The issues have all been made on GitHub for documentation and clarity and the work has been delegated appropriately. <br><br>
The command line interface for the program manager and pin manager have now been modified in our efforts to integrate the frontend and backend. POST requests for the web application are now available in addition to the command line option. The next big ticket item is to configure those requests to edit our pin mapping configuration file. <br><br>
Our overall focus for our project in its current state is to complete what features we have found to be feasible to complete within the first 5 weeks of this term. Most features have progressed far enough such that a decent amount of what we plan to put in is just web related (finish wifi setup and program manager pages, logging feature available through web page). Alongside feature development, we are also testing features that are more completely implemented such as our pin manager. This approach will slowly transition in the coming weeks into the entire team testing different parts of our system followed by efforts to create user documentation.
# Plan Update
Our current plan update is that each team member will finish the core functionalities of our project by the end of week 3 at the very latest. We fixed most of our Git problems by being able to have updated code in a branch in order to allow the web pin manager branch to communicate with backend pin manager scripts. We will continue merging branches and completing functionality in the upcoming weeks. Once we finish some more core functionalities with the frontend UI, we will then begin working on some of our stretch goals relating to our project.
# Conclusion 
As week 2 of the spring term approaches, the team will continue fixing our problems we had while creating the quarter 2 demo. The web team will ideally finish all frontend functionality by the end of week 3 by finishing up the wifi page, program manager page, and the pin manager page.  The backend program manager and pin manager code will be focusing on finishing that core functionality of our project by the end of the third week of the spring term. After completing the core functionalities by the end of week 3, the team will be continuing to work on our stretch goals and polishing our core functionalities.