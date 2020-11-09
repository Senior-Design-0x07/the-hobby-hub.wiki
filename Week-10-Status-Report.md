# Fall Term - Week 10 - Status Report
**Team:** 0x07 <br>
**Members:** Draven Schilling, Andrew Iliescu, Declan Bruce, Rock Boynton, Anthony Bartman <br>
# Executive Summary:
Last week we had worked on creating a rough draft of the presentation and at the beginning of the week we had received feedback on it. This week we looked at the provided feedback and updated the presentation to try and address the issues. We also each provided a further review of each other's sections. Finally, we had discussed and recorded the presentation as a group at the end of the week. Multiple takes had to be done in order to meet the required time constraints. A little extra work had been done on starting development with the BeagleBone since meeting with Dr. Schilling after he provided us with some resources. 

# Status Update: 
### Completed Milestones:
* Finished fall update presentation
* BeagleBone Green Wireless boards - learning how to boot them up with an OS
* Updated GitHub with tasks that team members can select so the group knows who is working on what
### Current Milestones:
* Finalize decision on which lightweight Linux distribution we will be using
* Continue learning how to boot up the BeagleBone Green Board with our chosen lightweight Linux distribution
* Begin prototyping and development, have members of the team select features they would like to implement first (through GitHub tasks)
### Actual/Estimated Effort
* For our tenth week of senior design, we have begun work on our actual Hobby Hub design!  We will be choosing an operating system first as well as getting the team used to working with the BeagleBone and booting up the board.
### Individual Contributions
* Draven: Worked on setting up the BeagleBone board with the initial Linux image. Conversed with Dr. Schilling about some BeagleBone setup guidance. Attended weekly meetings. Added some sections to the presentation and provided guidance on others. Worked with the group in actually recording the presentation. 
(Actual: ~6hrs, Estimated: ~6hrs)
* Declan: Worked on core features slides and participated in the video for our final presentation. Created discussion section for status report. Uploaded status report to GitHub wiki.
(Actual: ~4hrs, Estimated: ~4hrs)
* Andy: I worked on the presentation, specifically the market slide, and also went ahead and did formatting and aided with the other slides of the presentation. I looked into getting the BeagleBone to work so we can begin prototyping and showing proof of concept. I went ahead and also did the status update portion for the status report document and was present at all team meetings for the week.
(Actual: ~5hrs, Estimated: ~6hrs)
* Anthony: Finished fall presentation report evenly with the other group members. Continued researching and finalizing the full-stack development programs we will use for our web interface as well as researching many server-side frameworks, client-side frameworks, and mobile-app framework. Most likely, will use Flask as server-side, Angular as front-end, and Flutter or Ionic as a mobile-app framework.
(Actual: ~5hrs, Estimated: ~4hrs)
* Rock: Contributed the Library to Interface with BeagleBone IO slide, Use Case slide, and Plan Update slide to the Fall term presentation and provided guidance with other slides. Worked on the overall layout and line spacing to have a professional look. Worked with the group in actually recording the presentation. Attended weekly meetings.
(Actual: ~5hrs, Estimated: ~4hrs)

# Discussion
Our primary points of discussion as we approach the end of the term were completing our final presentation to showcase our design and what initial development of our project is going to look for each team member.
 As for the presentation, we tried to take a step back from the technical details perhaps mentioned in the System Requirements Specification report and instead include more digestible information for someone seeing the project for the first time. We felt it necessary to include slides related to the core features of our design as these features presented in a general overview lent the overall function of our design much more smoothly than not addressing them directly.
In terms of working on initial development of our design, it has been established what members of the team will be working on what sort of features but we have not yet put in a significant amount of time working with our BeagleBone boards. Issues have been assigned to team members on GitHub and the remaining days of this term will be used for initial development efforts and watching other senior design team presentations.
Also related to initial development, Draven was able to connect with Dr. Schilling as we were advised he may have worked with similar products in the past. From that interaction, Dr. Schilling was able to share a related book to the BeagleBone among other notes that have helped us figure out what we need to do.
# Plan Update
Now that we all have our BeagleBone boards, and have assigned tasks for each of us to work on in the GitHub, we can begin working on the implementation of our design. The tasks have been assigned priorities as well so everyone knows where to start.

To start off, we need to choose an OS for the board and set up our development environments. The OS will likely be a minimal Debian image. Our development will involve using our GitHub repo with an install script to set up the toolchains we will need to be using. From there, we move on to develop our core features: the systemd service where our program runs, and the program and pin manager at the heart of our program, moving on to the Wireless/Bluetooth capabilities once that’s done.
# Conclusion 
Looking towards week 10, we will be able to begin the development of our first tangible prototype after the arrival of our long-awaited hardware, the BeagleBone Green Wireless. We will all continue working on which Linux distro to use once we learn how to boot up the board easily.  
