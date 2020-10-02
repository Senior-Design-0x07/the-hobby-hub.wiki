# **Official Document Located Here** -->[Project Proposal](https://docs.google.com/document/d/1Z9PgY6ab87Ru6KYUXf10fAo3wzyl3-92-KnkUJVTNlY/edit?usp=sharing) <br>

### Senior Design Team 0x07
**Rock Boynton**<br>
**Draven Schilling**<br>
**Andy Iliescu**<br>
**Anthony Bartman**<br>
**Declan Bruce**<br>
**The Hobby Hub**<br>
**September 28, 2020**<br>

# Competing Product Review
Across numerous internet searches, we were unable to find any directly competing products. There may however be small scale, independent, open source software packages that would support a similar goal of running multiple programs at once. Unfortunately if any exist, none were popular enough for us to find them during our research and investigation. Therefore it seems unlikely that any product would combine both a software and hardware solution as well as simplifying pin mapping/management into one single package. <br>


We will discuss current possible solutions which address the overarching problem we are attempting to solve and consumerize. 

## Review of current multitasking options
Our solution attempts to solve a niche problem for the avid hobbyist embedded programmer. However, there have long been ways to mitigate these problems using just the typical default software packages that exist for hobbyist systems and enough experience. <br>

Primarily speaking, the first way a user could provide multi-program support is by just checking and running multiple programs within a single main loop. This is probably the most straightforward approach and the benefits of such are that it’s not very complicated and likely most hobbyists could implement it. And it’s a free, no hassle solution. However, its primary disadvantage is that it would be extremely inefficient. So much so that if there are any sort of remotely firm real time deadlines, it’s unlikely that the system would be able to reliably meet them. Additionally, it creates an absolute convoluted spaghetti code mess that’s hard to follow, document, and append. It’s for these reasons that other software solutions exist.<br>

A better solution to multitasking is by implementing a scheduling framework in their code. In our CE curriculum, we specifically focused on a round robin scheduler, however there are other standard scheduling mechanisms which the user could employ to run multiple programs at once. This approach requires in-depth knowledge of embedded systems to actually know how to create, implement, and test to get the best results using this option. Basically, that is to say it’s not a viable investment for the avid hobbyist programmer who likely doesn’t have a degree in computer engineering. <br>

Alternatively, the other major software based option is the use of a real time operating system. Many proprietary development boards come with their own on-board RTOS software package and even for those boards that do not, there exists a variety of open source 3rd party RTOS’s that are compatible with many different architectures. In conclusion, this solution may be a bit easier for individuals to use in a practical manner. Furthermore, this solution performs better in general than the user defined scheduling system by using only ~5% of system resources in total. Although these savings in system resources are enticing, the barriers to entry and setup time involved make it exceptionally demanding to start using an RTOS from the perspective of the average hobbyist programmer.
# Approach #1 - BeagleBone Mini-PC w/ Software Package
Our first approach is to use a BeagleBone Green Wireless mini PC with a Linux OS, our own custom program manager, and our own pin manager. The BeagleBone has many features that we can use in our design to test and develop our product. We will be using the BeagleBone as our dev board in order to prototype and demonstrate the proof of concept of the Hobby Hub and ensure it functions correctly. These features and design implementations will be expounded upon further through the rest of this report about our first design approach.

## System Block Diagram (Hardware and Software Components)
![Hardware-Software System Block Diagram Approach 1](<blockquote class="imgur-embed-pub" lang="en" data-id="a/ceBybsV"  ><a href="//imgur.com/a/ceBybsV">Hardware-Software System Block Diagram</a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>)<br> 
Figure 1 - BeagleBone Green Mini-PC  w/ Software Package <br> <br> <br>

Figure 1 describes our product and all of the components we will be building. We will be creating a software package with a custom program manager, pin manager, and web service potentially. The components that are inside a diamond shape like the web service are the team’s stretch goals. We will also be creating a hardware package as a stretch goal potentially adding wireless pins and increased I/O. The other component we will be building is a user interface where the user can easily upload programs to then be packaged and/or synthesized down to the BeagleBone Green Wireless mini PC and executed.

### Why did we select the BeagleBone Green Wireless mini PC?
We choose the BeagleBone mini PC because it has many GPIO pins, a powerful processor to handle multiple embedded programs, and USB and wireless interfaces in order to reach our project stretch goals. This development board is well-documented and it supports Linux distros out of the box. <br>
  
The BeagleBone mini PC has a massive 92 configurable I/O pins which the user can use to interact with embedded peripherals. It also has a miniUSB connection to allow easy direct DC power to the board as well as an easy connection to a computer. It doesn’t have any form of display port so we will be accessing the device through SSH. <br>

Another important factor for choosing this board is the 4 GB of flash memory and 512 MB of DDR3 RAM which should be plenty of computing power and storage in order to run our program package in addition to the many user defined programs. <br>
 
In terms of our stretch goals, this board has the wireless capabilities for this IEEE 802.11 b/g/n , 2.4 GHz Wi-Fi as well as Bluetooth 4.1 with BLE support. With these wireless capabilities on the board, this will accomplish our stretch goals of allowing a user to wirelessly connect using an app or website to their board from anywhere. This would allow the user to dynamically change which programs are running, provide error checking, viewing data, and adjusting pin mapping. Additionally, we have stretch goals to modify the dev board in order to support wireless pin I/O and even further increased I/O pins.

### Selected Linux Distribution 

The Linux distribution we choose will be using a minimal Debian or Ubuntu image to begin prototyping.  We want the operating system to be taking up the least amount of memory and processing power as possible to instead allow the user to upload and run as many programs as possible.  Using a minimal image of Debian or Ubuntu will achieve this efficiency we desire. In the long run as a stretch goal, we have ambition to create our own minimal UNIX based image which could run on the device. This would provide a more accurate representation of the store space used for what we need and would not waste valuable system resources on unused linux services.

### Programming Languages
One of the programming languages we will definitely be using is bash to run cmd-line scripts and commands. In terms of coding our custom program manager, we will be using C and possibly C++ to accomplish this goal because of its low level access and efficiency. Lastly, for a UI programming language, we will also be using C/C++ (Python, HTML, and Javascript are also viable candidates and we will explore this more and get to actually making it we will see what works best) . 

## Design - Meeting System Requirements
Our design begins with the BeagleBone Green Wireless mini PC. We will use this as our dev board for testing purposes, because of its fantastic functionality like the numerous GPIO pins and wireless capabilities. We will then create our program task manager to handle the user created programs. Once we are able to get it properly running on the dev board we will feed it a couple to test programs to ensure that it is efficiently carrying out its tasks. From there we will figure out how to create an easy installation process for the user and begin working on making a seamless and intuitive user interface to help the user upload files as well as show them the process manager. Once these tasks are completed, we will move towards completing our stretch goals which start off a cleaner and easier UI. 


## Cost Evaluation
The primary cost behind this approach would be that of the BeagleBone Green. According to large electronics distributors such as Amazon, we can purchase this board for as low as $59.90. Aside from the cost of the board, there could be a cost associated with licensing the software component of this project but this factor cannot be decided until a later date based on the functionality of our overall design. <br>

* The largest sum of BeagleBone Green boards we could foresee purchasing for the purposes of prototyping within this approach would be about (5) units, (1) for each team member. (1) Additional unit can be added to account for our final prototype.
* Total Estimated Cost: (6) x 59.90 = $359.40

In terms of development tools, this project will primarily rely on free IDEs already prevalent in the programming industry/community. If necessary, any testing equipment needed for analysis of our selected hardware can be borrowed from EECS throughout the year. <br>

In terms of applied effort, this project will take hundreds of hours from the team as a whole in order to reach key goals such as running multiple programs at once as well as simplifying the usage of key hardware components including I/O pins. There is potential for even more time invested provided that these key goals are implemented and our theoretical stretch goals can be pursued. The largest nonfinancial investment that we will be making is our time commitment as there will be many hours spent on simply improving the program task managers efficiency as well as simply debugging and troubleshooting errors we come across. Since this is a senior design course, we also need to make sure that our priority is getting a working prototype rather than a perfect design. <br>

The cost of a prototype would cost us the price of purchasing the BeagleBone Green. This holds true so long as we don’t include our time and effort as a monetary cost into the initial prototype’s price. <br>

Once we finish prototyping if we were to make this in bulk and sell it we would design and build our own board and Linux distribution (if we don’t have it already) so as to save money on acquiring materials, and in order to stay competitive we would need to price it between $55 - 80 depending on how large we would like our margins to be. Since we are creating a product that would reduce the need for purchasing multiple Arduino based devices we wouldn’t need to compete with that slice of the microcontroller market, but rather with the more robust boards that would allow an experienced developer to create their own variant of our creation. 

# Approach #2 - Software Package Only
Our second approach is to create an open source software application to synthesize all of the user’s programs into a single source file compiled down to a single binary package for a user’s own development board. Since we have already considered using a BeagleBone Green Wireless mini PC, we could use that in our testing, or our own raspberry pi, lower-cost Arduino, or Nucleo STM32 boards from previous projects that we have readily available.
System Block Diagram (Hardware and Software Components)
![Software System Block Diagram Approach 2](https://imgur.com/a/j8q5ehF)
## Figure 2 - Software only approach
Figure 2 shows what we envision our software only solution may provide. The user will provide their programs, then our software would synthesize them into a single C program with any necessary pin assignments and use the appropriate compiler for the user’s development board to compile the synthesized code into a binary executable to be run on the bare metal.

### Programming Languages:
* Due to this approach being software only, the number of different programming languages we may use here could be widespread or simply akin to that of the 1st approach (primarily C/C++) depending on progress towards implementing core features such a custom scheduler
* Beyond C for UI/embedded components, bash will be used to run command line scripts and commands
### Execution Environments
* Windows applications, such as a program you launch from your desktop
* Linux application, which is more popular for hobbyists
* A web application that the user can use on any platform with a browser
## Using Our Package
* One of the applications described in “Execution Environments”
* The user could also clone the project from our repo and run a setup script to use it from source
### Compatible Hardware
* ARM-based microcontrollers are very common within the hobbyist market and as Computer Engineering students, we all have dev boards with them so that would be a good place to start. Arduino Uno with the ATMega are also one of the most popular hobbyist microcontrollers
### Advantages
*Usable on a variety of microcontrollers
* Cheaper solution since we are not selling a physical product
### Disadvantages
* This solution may be much harder to actually implement
* Doesn’t allow for our wireless stretch goals and any hardware specific goals such as increased I/O
* Little room for scheduling/process management improvement since we won’t directly be managing multiple programs
* Requires more steps for the end user to use properly
* May have worse realtime performance since microcontrollers have less processing performance and may miss deadlines with too many programs running at once
## Design - Meeting System Requirements
Once complete, potential users would download our program most likely as a Windows application. Providing our project as a Windows application seems to be the most reasonable because a vast majority of computer users use Windows, thus giving our project a higher chance of reaching a wider audience. A current stretch goal in mind would be to have a website where users can download our end product. <br>

The program itself would synthesize multiple embedded programs together, with the first step being having users upload/import their programs into ours. Once the user’s code has been imported, it can be scanned for pin related keywords and then allow the user to map various pins in an easy-to-use visual format. Additional considerations may also need to be made for what microcontroller the user would like to compile their programs for.

## Cost Evaluation
Unlike our 1st approach, this approach offers the advantage of a very low direct cost. The primary driver of cost for a software only approach would be the number of hours of applied effort. As mentioned previously, sufficiently powerful and high quality IDEs can be found for free online, especially as a team of students. The total number of hours of applied effort for this approach may accumulate to a much larger sum, because many members of this team are more familiar with hardware related programming as opposed to pure software development. <br>

Just as with our 1st approach, there could be a cost associated with licensing the software component of this project but again this factor cannot be decided until a later date. <br>

It is also worth noting that even though this approach has a focus on software, the goal of our design is to be compatible with different microprocessor architectures therefore it would not be unreasonable for us to consider purchasing a microcontroller such as an Arduino Uno for the sake of compatibility.
## Engineering Standards & Constraints
### Engineering Standards
IEEE 802.11 (Wifi) 
* This networking standard has been used for LAN protocols that specify how the MAC address and physical layer protocols implement a wireless local area network (WLAN) with differing frequencies.

Bluetooth Low Energy (BLE)
* This standard has been modified and updated from the classic bluetooth protocol in order to reduce power consumption and cost while maintaining a similar communication range.  Many mobile operating systems support the Bluetooth Low Energy standard.
California Senate Bill 327 (SB-327) 
* This bill is the only legislative policy in place for IoT devices in the world. According to Legislative Counsel's Digest, this Senate Bill states that the manufacturer of any IoT device must equip the device with reasonable security features that can appropriately protect the information acquired by this IoT device.
DO-178B and MISRA C
* These standards define code quality for the avionics and automotive worlds respectively. While we most likely will not be developing any safety-critical systems with this project, it may be smart to review these standards in order to keep our firmware and embedded code clean, reliable, and efficient. It also serves to give us insight on how industrial products are developed and function.
Barr Group’s Embedded C Coding Standard
* Barr Group’s Embedded C Coding Standard was designed specifically to reduce the number of programming defects in embedded software. By following this coding standard, firmware developers not only reduce hazards to users and time spent in the debugging stage of their projects but also improve the maintainability and portability of their software. Together these outcomes can greatly lower the cost of developing high-reliability embedded software.



## Realistic Constraints
The realistic constraints section defines multiple how the design decisions are affected by the environment, stakeholders, and physical constraints which limit the product being built. The constraints we are primarily concerned with are cost, compatibility, usability, and maintainability.
### Cost
The first and arguably most important constraint is cost. It’s important that if we decide to use a development board, that we only end up producing a final product with the bare minimum of necessary features. That is to say, removing unnecessary features in order to reduce the final cost for the consumer. If the cost is not sufficiently low enough, then the product would have less marginal value overall making alternative options more convenient and therefore making our product obsolete. 
### Compatibility
Depending on the approach taken, it’s equally important that our product be compatible with as many possible platforms as possible. Especially if the chosen solution is software only, we would want our application to be portable across as many microcontrollers as possible in order to broaden our consumerbase. Likewise, we want to allow our product to be compatible with as many different types of pin-based software protocols such that it’s usability can be maximized with as many different embedded peripherals as possible including but not limited to GPIO, PWM, ADC, DAC, etc. 
### Usability
Another extremely important constraint is usability. After all, our product aims at consumerizing more complex embedded applications. If the end result does not properly make this process easier then we have failed as a product. Therefore, our product needs to actually make the interfacing and managing of programs along with any of our additional stretch goals consumer centric and force the learning curve as low as possible in order to be effective.
### Maintainability
Finally, we have maintainability. Our product needs to be able to run over a sufficiently long amount of time without propagating any crashes/errors. Either the physical device or the software package must not require a whole lot of user maintenance in order to be effective. Again, we are trying to consumerize complex projects and in order to be effective, the end user should not have to be heavily involved. 
