# Winter Term - Week 5 - Status Report
**Team:** 0x07 <br>
**Members:** Draven Schilling, Andrew Iliescu, Declan Bruce, Rock Boynton, Anthony Bartman <br>
# Executive Summary:
This week we continued both front end and back end development. On the back end, we began discussion and implementation of the pin manager. Additionally, we created the Dev user and set up the remote ssh development environment for the user. On the front end, research was done on running the web page as HTTPS (secure) but at the current moment we don’t plan to switch to HTTPS from HTTP until later in the project if necessary. 

# Status Update: 
### Completed Milestones:
* Updated GitHub with new tasks for each of the web pages that need to be worked on.
* Continued work on setting up a development environment for user programs. Setup has been complete but still needs to be documented for the user
* Added a dev user and updated the ssh login to show hobby-hub details
* Wifi script is completed. A recurring Cron task is being set up to run the script on a period basis to renew the DHCP license. We’ve now added it to the repo setup
* Setup resources were created to bring everyone up on the front end development.
* Investigation on HTTPS. However we don’t plan on switching to HTTPS unless necessary. 
### Current Milestones:
* Continue prototyping and development, adding comments and working code to existing GitHub issues
* Create basic pin manager functionality that takes requests and writes them to a common file and can read from the file 
* Continue development of the web UI to have a cohesive interface; include more features for the user to access from the web. Program uploader, Pin manager interface, wifi connect screen.
### Actual/Estimated Effort
* Going into our 5th week of development, we have started to really diversify our work between team members. Setting up a user environment for developing programs seems to have been a little more challenging than expected; especially since we’ve switched our primary development language from C++ to Python. As many embedded development support does not exist for python. The Cron job additionally had been more work than initially expected as relentless troubleshooting has been done in order to get the wifi script to run on a periodic basis; however we still haven’t got it to work properly.
### Individual Contributions
* Draven: This week I’ve continued looking at setting up a user development environment. Ultimately, the best solution seems to be remote ssh development with a dev user because we don’t have the scope to develop our own IDE… This week I set up the dev user, ssh login motd & pre-login auth. Also working on creating the ssh setup instructions for the user. (Actual: ~8hrs, Estimated: ~8hrs)
* Declan: Working on flutter frontend, assigned with creating program upload web page. Looking into web layouts that provide unique functionality to individual platforms, such as web and mobile (Actual: ~8hrs, Estimated: ~8hrs)
* Andy: Started learning how to use flutter and began familiarizing myself with Dart code. This is all so I can begin working on the website design for certain pages. I will also be familiarizing myself with flask and the restful api so I can get a better understanding of how the web server portion is going to work so that I can interact with it. (Actual: ~12hrs, Estimated: ~15hrs)
* Anthony: Researched how to run with Flask with https instead of http.  Assigned some tasks to the web team in order to finally start developing some functionality for the Flutter frontend.  Andy is working on WiFi screen, Declan is working on Program Manager UI, and Anthony is working on the Pin Manager UI in conjunction with Rock. (Actual: ~7hrs, Estimated: ~10hrs)
* Rock: I am currently working on the pin manager, which is a core feature of our project. I have been consulting with Anthony on how best to write the API to make it easy for the web service to access it. (Actual: ~12hrs, Estimated: ~10hrs)

# Discussion
At the start of our fifth week of winter term, we have finished a few OS related tasks for the dev user and started designing and developing our frontend. We are very excited about this as that was one of our main goals in the first half of the quarter. <br>
	Anthony has continued development on our front end and back end by researching running the backend using https vs http. He started to design and began assigning certain webpages to the web team. Andy will be working on the WiFi connectivity pages, Declan will be working on the program manager web page, and Anthony will be working on the pin/IO manager web page. Going forward, the web team and I will continue formulating our UI design. Anthony has also established setup scripts for our web server so other members of the team are able to aid in web development. <br>
Draven has been working on setting up the user development environment which is now using SSH and a dev user. Draven has also continued to support Andy in his efforts to create a wifi setup script.
Andy has been assigned a ticket on creating a flutter frontend web page to be used in conjunction with his WiFi scripts such that users can add their home network to the board on startup without having to input console commands. <br>
# Plan Update
As far as our plan moving forward, we will continue working on getting functionality of the pin manager working as well as beginning to build the actual website that the user will be interacting with. As of right now, we have ideas for four separate pages that are necessary: the program manager, the ping manager, the wifi configuration, and the home page. We are also currently trying to figure out how to set up VSCode to allow the user to use it for development. We are beginning to reach the end of the basic features that we need to implement and should hopefully finish a prototype within the coming weeks. 
# Conclusion 
Looking towards week 6, we will be continuing to power through the features we want to get implemented so we can end up with a basic working prototype. So far we have seen great success in implementing features and we are moving along at a reasonable pace. Looking towards the future we hope to be able to complete the basic functionality prior to our deadline so that we can begin working on stretch goals as well. 