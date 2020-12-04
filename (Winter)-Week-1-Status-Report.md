# Winter Term - Week 1 - Status Report
**Team:** 0x07 <br>
**Members:** Draven Schilling, Andrew Iliescu, Declan Bruce, Rock Boynton, Anthony Bartman <br>
# Executive Summary:
First week back, we all began to set up our BeagleBone boards with Draven’s help and the BeagleBone wiki page to flash a specific image to the board’s eMMC.  This week we began to assign issues on GitHub to team members . We all have been working together to get everyone’s board up and running. By next week, we will have finished an issue/feature or two for our demo in 2 weeks.  

# Status Update: 
### Completed Milestones:
* BeagleBone Green Wireless boards are all booted up with our image and flashed to the eMMC.
* Updated GitHub with tasks that team members can select so the group knows who is working on what
### Current Milestones:
* Begin prototyping and development, have members of the team select features they would like to implement first (through GitHub tasks)
### Actual/Estimated Effort
* For our first week of senior design, we have begun work on our actual Hobby Hub design!  We will begin researching and implementing specific tasks in order to create a demo in 2 weeks.  
### Individual Contributions
* Draven: Setup Beaglebone and documented setup steps in github. Provided support for helping other team members bring up their boards. Ran into router and SD card problems which were documented. 
(Actual: ~8hrs, Estimated: ~8hrs)
* Declan: I am working on creating a startup script for connecting to WiFi using the board. I am also looking into the usage of Flutter as a front end for any of our web-related features. Attempted to get my board up and running but ran into issues interacting with my microSD card (I have a USB to microSD card adapter!). Looking to get my board ready to go this weekend so our 2nd week may be entirely focused on development.
(Actual: ~5hrs, Estimated: ~4hrs)
* Andy: I am working on creating the test programs that will be used to show a demo in the next 2 weeks. These programs will be used to demonstrate our progress thus far. Also, I will be looking into OpenWRT and BuildRoot as embedded Linux development solutions. Also, I will be assisting in both the front end and back end of the web server wherever necessary should I complete my tasks earlier than predicted.
(Actual: ~5hrs, Estimated: ~10hrs)
* Anthony: Finished setup of BeagleBone with our 4GB Debian image flashed to the eMMc. Continued research on how to delete unnecessary packages that come with the BeagleBone image to lower the amount of resources used and stored on the board. Also beginning to learn how to put a Flask Web Server onto the BeagleBone instead of the preinstalled NodeJS. Continuing researching how to communicate between Flask and Flutter or Angular for our mobile/web frameworks.
(Actual: ~8hrs, Estimated: ~9hrs)
* Rock: Setup BeagleBone board with debian image and remote connection via ssh. Added/clarified steps on the GitHub issue page. I had a different WiFi setup due to my apartment’s network setup where I added the steps to resolve. I began research on the program manager, which will have a basic demo by next Friday.
(Actual: ~7hrs, Estimated: ~6hrs)



# Discussion
We all have our BeagleBone’s updated with the latest debian image provided. A few members ran into issues with the SD card connector being loose and needed to bend pins to get the BeagleBone to read from it and allow us to be able to flash the image.
	The next step was the WiFi setup to allow us to remotely connect and SSH into the BeagleBone. For most of us, this was straightforward using the SSID and password of our WiFi, however one of our apartment’s WiFi setup had a user account/logon system on a “open” WiFi network. This called for a few additional steps in order to get the connection established. 
	Now that we all have our devices set up for development, we are excited to get to work building out features and have small demos for some of the features hopefully working by the end of week 2.
	In general, our team is looking to have Draven and Rock focus on features such as the program manager/running multiple programs simultaneously while Andy, Anthony, and Declan will be working on establishing a web server/user interface.
# Plan Update
We configured the BeagleBones so that we can SSH into them and went ahead and flashed them to update the OS image currently on the boards. We have found out that the boards come with node.js preinstalled on the devices and will therefore need to remove that because it takes up too much valuable memory and it will not be used. Individually each member has been assigned tasks from the GitHub issues tab to begin working on so that we can show progress and reach a milestone within the next 2 weeks. This is done in order to keep us on track and make sure we don’t fall behind in our implementation or spend too much time in any one area. The biggest hurdles moving forward will be to lay the groundwork needed so that we may begin working on the more challenging goals we have set out to achieve and actually begin implementing our desired features. 
# Conclusion 
Looking towards week 2, we are hoping to get a solid start at laying the groundwork for the BeagleBone to allow us to dive deeper into implementing all of the features we outlined and hopefully even reaching the stretch goals. Our goal is to have a core feature working in some capacity within the next 2 weeks such that we can demonstrate our progress.