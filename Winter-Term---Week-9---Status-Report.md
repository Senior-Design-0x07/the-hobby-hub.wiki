# Winter Term - Week 9 - Status Report
**Team:** 0x07 <br>
**Members:** Draven Schilling, Andrew Iliescu, Declan Bruce, Rock Boynton, Anthony Bartman <br>
# Executive Summary:
As we approach the end of the winter term, we are keeping in mind what must get done in the limited number of work weeks remaining. Our focus is to ensure that as many of the core features we intended to create at the beginning of this project are intact in their best form for the end of this project. That being said, we are taking extra care to ensure we are not wasting time on aspects that lack priority. Integration between different core features is another concern as we look towards week 10. We already plan to make improvements to our command line utility for controlling running programs as well as our pin manager for viewing/editing pin status information. Other efforts will be put forth towards connecting existing web pages with the scripts/backend interactions that will make them fully functional.

# Status Update: 
### Completed Milestones:
* Finished quarter 2 presentation and recording
* Created basic front end demo showing the pin manager, program manager, and wifi login pages
* Linked all of the web UI pages together so you can navigate through them
* Bug fixes to the setup resources in general
* Fixed problems with the command line utility which prevented the Dev user for executing some commands because of permission issues
* Modifications for the pin manager to be more “library-esk”. Modified the JSON format to be more readable for the web UI
* Added additional wrapper methods to the python library
* Work on the wifi page design has completed. Back end scripts to accompany the page have been merged in and are ready
### Current Milestones:
* Prepare for presentation Q/A on thursday/friday week 10.
* Finish updating back end pin manager code. Add functionality for more pin types.
* Finish command line utility debug and transfer functionality. This will allow the user to test their programs and stage them for the program manager to pickup.
* Start work on logging functionality at the beginning of spring quarter. 
* Integration all around. A lot of the page functionality need linking to back end scripts and vice versa.
### Actual/Estimated Effort
* During our 9th week, we really worked on pulling a lot of the work we’ve each been doing together in order to create a cohesive presentation and demo for the end of winter quarter. We knew that it was going to be a big week which required a lot of work to pull everything together and ultimately it worked out to about what we expected. The development was a bit more than we ideally would have needed, however we had fallen a little behind in the previous week for midterms in other classes but the presentation creation and recording went a little smoother than anticipated. So all in all everyone put in a lot of effort this week and things got pulled together nicely.
### Individual Contributions
* Draven: This week I’ve continued work on the command line utility. I've figured out a way to circumvent the permissions for the kill command; this is useful for a variety of the command line utility. Additionally, I've supported the pin manager updates. Along with everyone else, I’ve worked on the quarter presentation. (Actual: ~8hrs, Estimated: ~8hrs)
* Declan: Worked towards creating a widget to support a variable amount of icon buttons, still in progress. Goal going forward is to complete all of our web pages that respond to user input meaningfully (Actual: ~8hrs , Estimated: ~8hrs)
* Andy: Created more features that the wifi page can use like scanning for local networks. Also, worked on the final presentation and came up with a strategy for how to make the demo. (Actual: ~8hrs, Estimated: ~8hrs)
* Anthony: Setup the quarter 2 demo from the web side that will showcase our basic pin manager, program manager, and wifi login pages. Will be continually working with Rock to perform HTTP post requests to edit the real pin_mapping json file this week to potentially add this to our quarter 2 demo. Next steps are for the pin manager page to be have basic functionality. (Actual: ~10hrs, Estimated: ~9hrs)
* Rock: This was a heavy week. I implemented the Pin class in our pin manager as well as abstraction methods from the adafruit library. I also helped develop the demo and integrating the web and source code branches. Presented end of quarter presentation slides (Actual: ~15hrs, Estimated: ~12hrs)

# Discussion
For the 9th week of winter term, we placed a lot of focus on preparing a presentation to signify the progress we’ve made. In that pursuit, we realized that there may be more work involved that originally perceived in terms of integrating multiple working components of our project together. We realized that as we prepared a demonstration for our winter term presentation and we ran into issues between core features. Going forward, we will be more prepared to spend time connecting different parts of our project. <br>
	At first glance, our project appears to have the most work left on the web development side yet we still are making efforts to improve core features that are already working as intended. Now, we are able to switch between our three primary web pages with ease. A working web page currently exists for our pin manager while visual templates are in place for the remaining web pages (program manager and wifi login). Based on the way Andy built the wifi login scripts, it should be relatively straightforward to connect the wifi login page with the backend. The program manager web page may pose different challenges, depending on what we will allow the user to do. <br>
	Rock has steadily put work into improving our pin manager so that it works how we believe the user would want it to. Rock has collaborated with Draven in order to enhance the pin manager’s functionality while also working with Anthony such that pin status information could be seen from a web page. Andy has expanded upon the previous set of wifi scripts by including the ability to scan for local networks. This will prove to be essential for simplifying the user experience in terms of connecting to a local network. Draven has also worked on his existing command line utility that allows users to pause and continue running programs. Special permissions exist surrounding the “kill” system command, therefore he has been looking into ways to perhaps circumvent these restrictions. <br>
	Overall, we are looking forward to reaching a stable point in our web development such that everything functions how we envisioned. Furthermore, we will be working towards fine tuning our core features so that they integrate together cohesively at the end of this project.
# Plan Update
Our current plan update is that we will continue to work finalizing basic functionality of the pin manager and program manager for our quarter 2 demo. We will record our quarter 2 presentation and demo this week. We are beginning to reach the end of the fundamental features that we need to implement and will finish a demo within the end of this week for our final winter term demo and presentation.
# Conclusion 
As week 10 approaches, the team will be working on our final functionalities for our quarter 2 demo as well as creating the final presentation for the end of term. We will continue finalizing our demo and finishing up our presentation for the end of the quarter. Once our presentation and demo is finished, we will begin enhancing existing core features and starting some of our stretch goals, while also beginning to work on our section of the MSOE Senior Design booklet.