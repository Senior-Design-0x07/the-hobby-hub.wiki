# Winter Term - Week 3 - Status Report
**Team:** 0x07 <br>
**Members:** Draven Schilling, Andrew Iliescu, Declan Bruce, Rock Boynton, Anthony Bartman <br>
# Executive Summary:
We have continued completing tasks for our BeagleBone. We have a working version of the program manager as well as the test programs so that we can demo our progress. We have linked our Flutter frontend and Flask backend together and use the test programs from our backend web interface. We have gone further in creating a more user friendly environment by creating a wifi script that allows for easy user connection on startup. Work was continued on a development environment for user programs.

# Status Update: 
### Completed Milestones:
* Updated GitHub with tasks that team members can select so the group knows who is working on what
* Initial draft of basic program manager is complete and finishing review
* Started work on setting up a development environment for user programs. This environment will be on the Windows machine
* Made additional basic test programs that run on the BeagleBone
* Web UI now connects front & back end and a button request is working properly
* Wifi script draft is complete and awaiting review
### Current Milestones:
* Continue prototyping and development, adding comments and working code to existing GitHub issues
* Create basic pin manager functionality that takes requests and writes them to a common file and can read from the file 
* Update web UI to have a cohesive interface; include more features for the user to access from the web
* Figure out how to get the web UI to host on wlan rather than over USB
* Continue work on how to develop frontend and backend with the web team
* Continue work on setting up user program development environment
### Actual/Estimated Effort
* Going into our 3rd week of development, we have completed a script such that users can connect to their home wifi network using just the network’s SSID and passphrase. Beyond that, we have a working demo showing test program functionality when activated from a web page. Going forward, development will continue on less established features such as the user program development environment and pin manager while we incremental advance existing features like our program manager
### Individual Contributions
* Draven: So far this week I've worked on setting up the environment for developing user programs. Downloading the libraries on windows has been quite challenging thus far so the work is incomplete. Otherwise I have provided support on the wifi script and web server. Also modified the setup script to allow other parameters. (Actual: ~10hrs, Estimated: ~8hrs)
* Declan: For this week, I mostly focused on learning how we enhance the front end side of our web features such as launching our test programs from a web page. I’ve been working through issues related to remote development using VSCode which should be resolved in the near future. (Actual: ~8hrs, Estimated: ~8hrs)
* Andy: This week I completed the wifi script to allow a user to connect to the internet using nothing more than their SSID and password without having to run any commands. Did research on Flutter to be used as the front end for our web server as well as familiarizing myself with the syntax. Was present at every meeting this week. Also, I looked into remote debugging between VSCode and the beaglebone board. (Actual: ~12hrs, Estimated: ~10hrs)
* Anthony: Continued research on how to delete unnecessary packages that come with the BeagleBone image to lower the amount of resources used and stored on the board. Created a RESTFul Flask Backend web server that can serve our Flutter front end.  Created a Python dependencies script and web setup script to copy the web directory to our custom systemd directory onto the board.  Continuing researching how to set up our development with our Flask Backend and Flutter frontend for our mobile and web frameworks.  Also, hooked up all the web stuff with Draven’s systemd service to run on boot of the BeagleBone.(Actual: ~13hrs, Estimated: ~11hrs)
* Rock: This week I integrated the program manager into the existing repositories structure. The program manager is now called on boot by the systemd service and outputs the currently running programs to a text file to be retrieved at a later time for further management. Additionally, I reviewed and merged a couple PRs relevant to our small demo coming up. (Actual: ~9hrs, Estimated: ~8hrs)

# Discussion
At the start of our fourth week of winter term, we are now able to demonstrate basic functionality of our project on both the program manager and web side, so we are very excited about that as that was one of our main goals in the first half of the quarter. <br>
	One point of focus for our group has been figuring out what packages we should keep on our board so that we do not waste any precious memory on our board. Our current approach is that we should continue development as is and then develop a script in the near future which incrementally installs the necessary packages that our project actually needs. <br>
	Anthony has continued development on our front end and back end which now supports running some of our test programs from a web page. Going forward, we hope to refine the front end to include more features for the user to access. Anthony has also established setup scripts for our web server so other members of the team are able to aid in web development. <br>
Similar to last week, Draven and Rock have been putting work into the core features of our project. Draven has worked on setting up the user development environment which is currently slated to run on a Windows machine. Aside from that, Draven has provided support to Andy working on the wifi setup script and Anthony working on the front end and back end of our web server. Draven layed out our initial incremental development strategy which highlights which features our team plans to work on each week going forward. <br>
Rock has continued working on our program manager feature, focusing on integrating the feature into our existing repositories structure so that we have a cohesive demo for our board. Currently, the program manager runs on boot using the systemd service established by Draven last week. From there, we receive output to a text file denoting what programs are currently running. Steps such as this will go towards analytics displayed to the user (likely through our web interface). For the first 3 weeks of actual development, Rock and Draven have been the primary sources for reviewing the teams work prior to accepting pull requests. With consistent review of new code/features, we can mitigate some of the complexity in our project’s structure by staying organized and ensuring new features mesh well with existing features. <br>
Andy worked on the wifi setup script, which currently accepts an SSID and passphrase from the user to allow them to more easily connect to their home wifi network on their board. With a version of our wifi setup script complete, he has also put work into getting more familiar with front end development using Flutter and remote development using VSCode using online tutorial and documentation. <br>
	I’ve focused on continued learning towards how the front end and back end of a web server interact with each other. My current objective is to work on the front end so that we are able to provide an informative and pleasant interface to the user.
# Plan Update
As far as our plan moving forward, we will continue to work through our GitHub issues, now focusing on getting a basic pin manager working, we are looking to package our library for user development, and begin building the front end portion of our website.
# Conclusion 
Looking towards week 4, we will be getting further with finishing up basic design features and functionality, like the pin manager and the necessary user libraries, for our board and start working on creating a UI that looks appealing using Flutter. Our goal going forward is to begin implementing another core feature while ensuring the demo is working properly to demonstrate our continued progress of the Hobby Hub.