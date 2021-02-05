# Winter Term - Week 8 - Status Report
**Team:** 0x07 <br>
**Members:** Draven Schilling, Andrew Iliescu, Declan Bruce, Rock Boynton, Anthony Bartman <br>
# Executive Summary:
Over the past several days, we have established how to communicate from the web frontend to its backend in order to read JSON files. This will eventually lead into a pin manager web page where the user can see defined pins with their function which we have been working towards for the past few weeks. We were able to demonstrate some web functionality, yet we still have room for improvement in terms of each web pages function. Aside from the web, multiple individuals have contributed to the development of our pin manager, each of which we may hopefully merge together easily in the near future. Equally worth noting is the work done to allow users to view/modify programs on the board using a command line utility.

# Status Update: 
### Completed Milestones:
* Created basic front end demo showing the pin manager
* Bug fixes to the setup resources in general
* Worked on the command line utility that allows the user/developer to interact with the programs (list, stop, pause…). Functionality for Pause & Resume is added. Problems are found for sending signals from non sudo user.
* Modifications for the pin manager to be more “library-esk”. 
* Created python package for user dev library. Still not fully functional though.
* Work on the wifi page has begun. Hoping to have the page finished before the end of the quarter.
### Current Milestones:
* We want to begin working on the end of the quarter presentation. At least have an outline created this week.
* Finish updating back end pin manager code and get the python package actually working.
* Finish command line utility functionality. This will ideally replace the expanded program manager functionality. The command line utility is better since it will be more versatile and allow the user to interface with. 
* Continue development on the web UI. Still working towards pages including a program manager, pin manager, wifi connection page, and possibly a central home page. Future plans still include a page for logging errors or data, depending on progress on pages for core features
### Actual/Estimated Effort
* In the 8th week, we’ve tried our best to start tying together multiple aspects of the project. Integration between the command line utility, the pin manager back end with the front end, and even talking about how we are going to have all of the web pages integrate cohesively. This week and last specifically we’ve been very distracted by midterms and other classes so we haven’t been able to make as much meaningful progress as we hoped; however, this week we’ve gotten caught up and are eager to make significant updates.
### Individual Contributions
* Draven: This week I’ve worked on the command line utility and added options for pause and continue. Additionally, I've modified the pin manager to act more as a library and attempted to create a python module from the source. The module is up, however additional testing needs to be done. (Actual: ~8hrs, Estimated: ~8hrs)
* Declan: This week I’ve been looking towards what would be beneficial use cases for each web page in terms of the end user. Next for our web pages is to get each page with the optimal layout, supported by whatever behavior the page calls for. I’ve mostly been concerned with a program manager page, but we deviated from creating this page earlier due to the switch to on-board development (Actual: ~7hrs , Estimated: ~8hrs)
* Andy: Set up a flutter page for connecting to wifi and implemented more scripts to configure the functionality of the device in relation to connecting to the internet wirelessly. (Actual: ~9hrs, Estimated: ~10hrs)
* Anthony: Continued learning best practices for organizing a flutter project and how to code with Dart and Flutter. Got a working JSON readable HTTP get request on Flask backend to communicate with the flutter frontend to be displayed properly. Will be working with Rock to perform HTTP post requests to edit the real pin_mapping json file this week. Next steps are for the pin manager page to be completely working functionally and then the design will come next. (Actual: ~6hrs, Estimated: ~7hrs)
* Rock: Finished coming up with the fundamental use cases for the user including how they will obtain physical pins as calls to the API we develop (as a python module). Customization through the web UI will also be supported. Working on getting those features implemented to be ready for a demo next week. (Actual: ~10hrs, Estimated: ~12hrs)

# Discussion
For the 8th week of winter term, we are still looking to complete essential features such as the program and pin managers. As mentioned, we haven’t made as much progress as we had originally hoped due to the workload from other classes. Regardless, we plan to have what the individual components we’ve been working on these past few weeks connected together. <br>
	For the pin manager, a Python module was created to support pin functions we create. The thought is to provide a uniform way for users to obtain/request certain physical pins. Also, we are working to support these pin operations through a web page. Rock and Anthony will be working together over the next week or two in order to integrate the pin manager with the web side of our project. Because we’ve already transferred pin information via a JSON file and HTTP requests, the current plan is to use HTTP post requests in order to edit one of said JSON files. <br>
	Part of the time we’ve spent recently has been targeted towards use cases or how we can provide features that behave how users want. We also want to establish some structure for the video presentation so that it connects with what we’ve planned to do originally. Beyond that, we seek to have a working demonstration connecting multiple features ready for this upcoming presentation.
# Plan Update
Our current plan update is that we will continue to work finalizing functionality of the pin manager and program manager for our quarter 2 demo. We will begin to work on our final quarter 2 presentation in the upcoming week. We are beginning to reach the end of the fundamental features that we need to implement and will finish a demo within the coming weeks for our final winter term demo.
# Conclusion 
As week 9 approaches, the team will be working on our final functionalities for our quarter 2 demo as well as creating the final presentation for the end of term. We will continue finalizing our demo and basic functionalities of our design in the coming weeks. Once our presentation and demo is finished, we will begin enhancing and starting some of our stretch goals for the project.