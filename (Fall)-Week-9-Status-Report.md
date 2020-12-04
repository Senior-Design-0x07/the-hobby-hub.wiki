# Fall Term - Week 9 - Status Report
**Team:** 0x07 <br>
**Members:** Draven Schilling, Andrew Iliescu, Declan Bruce, Rock Boynton, Anthony Bartman <br>
# Executive Summary:
Last week, we had submitted the System Requirements Specification rough draft and received feedback soon after. This week was focused on looking back on that feedback and making the appropriate revisions and submitting the final SRS report. Additionally, our hardware finally arrived so devices were distributed amongst group members and development on setting up the board has begun. Currently, there is an issue with installing the Windows tools but we are hoping to have that issue resolved within the next week. Finally, some additional discussion had taken place on the topic of the web service and figuring out exactly the best starting point there.

# Status Update: 
### Completed Milestones:
* Completed our System Requirements Specification final draft
* BeagleBone Green Wireless boards acquired and distributed to the team members
* Updated GitHub with tasks that team members can select so the group knows who is working on what
### Current Milestones:
* Come together and discuss how we will begin working on a comprehensive presentation of our project thus far
* Begin prototyping and development, have members of the team select features they would like to implement first (through GitHub tasks)
* Finalize decision on which lightweight Linux distribution we will be using
* Learn how to set up the BeagleBone board with our chosen lightweight Linux distribution
### Actual/Estimated Effort
* For our ninth week of senior design, we plan to put together our project presentation and begin work on our actual Hobby Hub design! We have all received our boards as of writing this status report. We will be choosing an operating system first as well as getting the team used to working with the BeagleBone.  
### Individual Contributions
* Draven: Added Many initial GitHub task descriptions. Provided revisions to the SRS report where applicable. Worked on setting up the BeagleBone board with the initial Linux image. Encountered problems with installing the software tools on our laptops. Working on resolving this currently
(Actual: ~6hrs, Estimated: ~6hrs)
* Declan: Pivoted on description of “wireless io pins” as a system capability. Reviewed the System Requirements Specification final draft in terms of content, grammar, and organization. Worked with a team to resolve advisor comments. Uploaded status report to GitHub wiki.
(Actual: ~3hrs, Estimated: ~3hrs)
* Andy: I made corrections to the custom pin manager as per our feedback as well as updating the system operating conditions portion of the SRS report. Finally received our board and began tinkering around with it to get a feel for it before we begin physically working on the project. I also made a google sheets document to keep track of the total hours everyone has worked on the project as per our advisors recommendation and updated everyone's hours through week 8. I went ahead and also did the status update portion for the status report document and was present at all team meetings for the week.
(Actual: ~5hrs, Estimated: ~6hrs)
* Anthony: Finished SRS report evenly with the other group members. Continued research on everything dealing with our web interface. I spoke with Dr. Lembke in order to help clarify how to start our project from the server-side and set up our new BeagleBone Boards properly. Continued finalizing what Full-stack development programs we will use for our web interface as well as researching many server-side frameworks, client-side frameworks, and mobile-app framework.  Most likely, will use Flask as server-side, Angular as front-end, and Flutter as a mobile-app framework.
(Actual: ~5hrs, Estimated: ~4hrs)
* Rock: Addressed Dr. Durant’s comments on the System Requirements Specification including enhancing the figure captions and adding to the performance section. Begun investigating which Linux distribution we will use, an install script for development, and a wifi connection script
(Actual: ~5hrs, Estimated: ~5hrs)

# Discussion
This past week, we were able to finalize our System Requirements Specification report per the feedback we received on the rough draft. Aside from the report, our BeagleBone Green Wireless boards arrived not long ago and they are now in the hands of each individual team member. Looking towards the near future, kickstarting a prototype of our design, creating a presentation to showcase our design, and assigning individual software/hardware tasks appear to be the remaining work for this term of senior design.
Another discussion topic we talked about was when we reached out to Dr. Lembke to confirm that our web framework selections would be a sufficient choice for our project.  We conversed about using OpenWRT, Flask, Lighttpd, Angular, Flutter and a few other server, client and mobile frameworks. Dr. Lembke recommended Lighttpd solely for the reason that he has used it before and it is fairly lightweight.  Nonetheless, he explained that there are many options out there for creating web apps with specific language and frameworks. We should choose frameworks that pertain to our project and go with it.
The last thing we talked about was the general process in setting up the web server on the board by installing an OS, setting up WiFi, downloading the packages necessary for the server-side framework we choose, and then connecting to the board from a browser with the board’s IP address. We will be using this approach to begin prototyping our design once we select our lightweight OS system. 
In terms of working on the project, we decided that we will be able to work on whatever we would like. In general, Draven and Rock will be working on the low-level OS system, pin manager, and SystemD config while Andy, Declan and Anthony will be working on the Web and Mobile App UI and designs. During Week 9, we will be assigning hardware/software tasks to team members that pertain to their interests while also understanding we need to implement key features first versus our stretch goals.
# Plan Update
Following the end of week 8, we finalized the System Requirements Specification Report. We have finally received our BeagleBone boards from Amazon in no less than a week once we decided to swap vendors. This will finally allow us to begin prototyping our design. Moving forward, we will be assigning specific tasks to individual group members so that we can begin learning how to properly interface with our board and start our design work. Experimenting with the boards will help us develop a more concrete plan for developing our design. Furthermore, we can make sure that steady and continuous progress is made throughout the entire duration of this project provided we prepare and plan accordingly.

In hopes of generating a working/complete design by the end of the year, we are gradually discerning which features are most important and prioritizing initial development efforts such that we focus on the core software/hardware components inherent to said crucial features.
# Conclusion 
Looking towards week 9, we will be able to begin development of our first tangible prototype after the arrival of our long-awaited hardware, the BeagleBone Green Wireless. From here, current and future discussions should cover what components we need to bring together for our presentation as well as what team members will be working on what initial development tasks through GitHub.
