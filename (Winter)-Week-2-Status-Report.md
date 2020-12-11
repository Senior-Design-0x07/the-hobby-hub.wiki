# Winter Term - Week 2 - Status Report
**Team:** 0x07 <br>
**Members:** Draven Schilling, Andrew Iliescu, Declan Bruce, Rock Boynton, Anthony Bartman <br>
# Executive Summary:
This week we started getting somewhere with meeting our goals. After tinkering on Github and making updates necessary for a coherent workflow (like creating templates) we have begun completing tasks for our BeagleBone. We have a working version of the program manager as well as the test programs so that we can demo our progress. We have created the back end of our web server and are now looking towards making and linking it with the front end. We discussed whether development should take place primarily in C/C++ or Python moving forward. 

# Status Update: 
### Completed Milestones:
* All members have BeagleBone Green Wireless boards are all booted up with an image and flashed to the eMMC
* Updated GitHub with tasks that team members can select so the group knows who is working on what
* Initial draft of basic program manager is complete
* Systemd service to start our programs is complete
* Made some basic test programs that run on the BeagleBone
* Created PR and issue templates
### Current Milestones:
* Begin prototyping and development, have members of the team select features they would like to implement first (through GitHub tasks)
* Continuing to prepare a demo for next week for Durant.
* Create basic pin manager functionality that takes requests and writes them to a common file and can read from the file 
* Get a basic button request from the web app to execute a program on the BeagleBone
* Setup user program development environment
### Actual/Estimated Effort
* For the second week of senior design, we began to work on our program manager, initializing a Flask backend, creating C++ and python test programs, a WiFi and Systemd script, and making a git repository for our project. We will continue to prepare for our demo in week 3.
### Individual Contributions
* Draven: I helped other teammates with board bring-up & reflashing when needed. Provided some issues and sprint planning for the overall team. Provided guidance to team members with Linux related process questions. Created issue and pull request templates. Setup initial repository install scripts and structure. Created Systemd service as an initial entry point into our code. Reviewed other team members' pull requests. 
(Actual: ~10hrs, Estimated: ~8hrs)
* Declan: I got my board running and connected to my home wifi consistently. I’ve gone through several tutorials on Flutter such that I can help Anthony work on issues related to our web UI and web server. Currently, the wifi setup script has been taken on by Andy but we are on the same page in terms of what the script must accomplish. I wrote the status report discussion and posted the report to our GitHub wiki.
(Actual: ~8hrs, Estimated: ~8hrs)
* Andy: This week I created two sets of sample user test programs in both C++ and Python to access the user LEDs on the BeagleBone green board and cause them to flash. Created a shell script to install the directory in the proper location as well as compiling the C++ code. Discussed with Dr. Rothe about creating a wifi script to allow the user to connect to the internet easily, as well as almost completing the shell script. Did research on Flutter to be used as the front end for our web server as well as familiarizing myself with the syntax. Was present at every meeting this week, and helped a member reflash their board. Also, I looked into remote debugging between VSCode and the BeagleBone board.
(Actual: ~14hrs, Estimated: ~10hrs)
* Anthony: Continued research on how to delete unnecessary packages that come with the BeagleBone image to lower the amount of resources used and stored on the board. Created a RESTFul Flask Backend web server running on the board.  Created a script to install a Flask Backend Web Server on the board for other members of the team.  Continuing researching how to communicate between Flask and Flutter for our mobile and web frameworks.  
(Actual: ~13hrs, Estimated: ~11hrs)
* Rock: Completed a major milestone which was [creating a program manager](https://github.com/Senior-Design-0x07/the-hobby-hub/issues/7) for the BeagleBone. This allows the users to put their source code (currently supporting Python, C, and C++) that they want to run in a directory, compile them if needed (for the C/C++ files), and kick them off in their own processes. This turned out to be a bit more difficult than I had anticipated, but I’m happy with what I got accomplished. There will likely be additional functionality that will be added as needed.
(Actual: ~12hrs, Estimated: ~10hrs)

# Discussion
At the end of our 2nd week of winter term, our goal is to be able to demonstrate our project’s purpose in a basic sense.
	Draven and Rock have been working towards establishing key features in our source code. Draven has been working on a Systemd service which provides a way to run programs on boot. Beyond that, Draven has helped everyone troubleshoot the process of getting a Debian image onto our boards and connected to our personal wifi networks. Draven has also helped review other individuals' work in terms of GitHub issues and pull requests. Pull request and issue templates were put in place such that our GitHub documentation going forward has a sense of consistency and quality in terms of what information is recorded.
	Rock established basic functionality for our program manager. This allows the user to put their source code on the board within a directory and then start said programs. We currently support running Python, C, and C++ on the board.
	Anthony has been working towards fully understanding how front-end frameworks communicate with backend frameworks. As a baseline, he has created a basic RESTful Flask backend on our board. Future testing will go towards how to statically provide a Flutter web page to the user through our Flask backend. Aside from that, Anthony is working towards establishing a script that sets up server related files on our board such that Andy and myself can help him work on the front end.
	Andy created simple test programs in C++ and Python that blink certain user LEDs on our board. Andy has also begun familiarizing himself with Flutter, again, such that we can support Anthony in his effort to set up the web component of this project. Aside from that, Andy has taken the lead on developing a script that accepts an SSID/passphrase and allows that connection to be remembered by the board. Last week, the most manageable method for establishing your preferred network was through the use of “connmanctl” which would have required the user to interact with a lengthy string in order to connect to a certain network. Our goal is to only ask for the SSID/passphrase from the user while our script takes care of the rest. As of right now, Andy has a lead towards how we can set up the network connection using only the aforementioned SSID/passphrase, more on this soon.
	I (Declan) have most recently been working on familiarizing myself with Flutter so that I can help Anthony when he needs it. It took quite some time to get my board set up 100% correctly, but thankfully due to Draven’s help, I was able to get everything settled. Initially, I’ve focused on the wifi setup script but, as mentioned, we decided it would be best if Andy took the lead on this task. Learning about Flutter was relatively straightforward due to the abundance of tutorials available online, however, learning how to write shell scripts proved to be more difficult.
	Several users of our team (namely Rock and Andy) have found that remote debugging using VScode and SSH proved to be useful for future development efforts, but this method of development has not been officially set as the standard for our team moving forward (yet).
Lastly, we discussed whether we and the end users of our project should develop code in Python or C. BeagleBone documentation noted that Python code runs about 32 times slower than C code. We will keep this difference in mind as we continue development, but due to its ease of use for the end user, we landed on primarily using Python and then employing C code as an alternative if necessary.
# Plan Update
With everybody’s BeagleBone set-up for development, we have really started to get some work done and make progress! As far as our plan moving forward, we will continue to work through our GitHub issues, now focusing on getting a basic pin manager working along with the program manager. Additionally, we are looking to package our library for user dev, create a script for users to easily connect to wifi, get basic functionality working on the web site. 
# Conclusion 
Looking towards week 3, we will be getting our demo ready for Dr. Durant. We are hoping to have a basic website that can interface with one of our BeagleBone test programs using the Flask Backend. After our demo is completed, our goal is to begin implementing another core feature while ensuring the demo is working properly to demonstrate our continued progress of the Hobby Hub.