<!-- Copy and paste the converted output. -->

<!-----
NEW: Check the "Suppress top comment" option to remove this info from the output.

Conversion time: 2.055 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β29
* Mon Nov 02 2020 10:52:40 GMT-0800 (PST)
* Source doc: System Requirements Specification Report - Final Draft
* This document has images: check for >>>>>  gd2md-html alert:  inline image link in generated source and store images to your server. NOTE: Images in exported zip file from Google Docs may not appear in  the same order as they do in your doc. Please check the images!


WARNING:
You have 5 H1 headings. You may want to use the "H1 -> H2" option to demote all headings by one level.

----->


<p style="color: red; font-weight: bold">>>>>>  gd2md-html alert:  ERRORs: 0; WARNINGs: 1; ALERTS: 2.</p>
<ul style="color: red; font-weight: bold"><li>See top comment block for details on ERRORs and WARNINGs. <li>In the converted Markdown or HTML, search for inline alerts that start with >>>>>  gd2md-html alert:  for specific instances that need correction.</ul>

<p style="color: red; font-weight: bold">Links to alert messages:</p><a href="#gdcalert1">alert1</a>
<a href="#gdcalert2">alert2</a>

<p style="color: red; font-weight: bold">>>>>> PLEASE check and correct alert issues and delete this message and the inline alerts.<hr></p>



# **The Hobby Hub** \
System Requirements Specification Report

**Senior Design Team 0x07**

Rock Boynton, Draven Schilling, Andy Iliescu, Anthony Bartman, Declan Bruce


## **October 30, 2020**


# Table of Contents


[TOC]



# Introduction


### System Purpose

The interest in hobbyist embedded projects has been growing substantially over the past few years. With companies such as Arduino and Texas Instruments making it easier than ever to create, test, and publish embedded electronics projects, it’s not surprising that individuals are seeking out these fun development boards. Unfortunately, the introduction cost of buying multiple boards and the tangible knowledge necessary to work with them both provide massive barriers to entry for the aspiring automator.

The purpose of this technology is to lower those barriers to entry while providing an expandable solution that makes user to machine interfacing seamless. We aspire to make the embedded development process more streamlined and overall easier to achieve more complex solutions while ensuring the customer can fully maximize the resources provided to them by their board such that they don’t feel like the features they pay for are being wasted. 


### System Scope

In order to meet our projected hobbyist market’s needs, we have decided to develop a product called “Hobby Hub” which provides features critical for this growing market. First and foremost, our design will streamline the embedded development process by compartmentalizing a system of programs into smaller, easier to manage programs which will be executing simultaneously. Simultaneous execution will reduce code complexity by providing built in task management and reducing the overall project size which will allow better maintainability. Likewise, the device will improve cost efficiency by allowing the user to continue to reuse the device for many purposes until the system is out of allocatable resources which far outweighs the cost of multiple embedded boards as an alternative. Finally, our project goals include ensuring the efficiency of the program and I/O allocation process while establishing a user interface that is the highest possible quality possible to extend our system’s ease of use. 

Within the overall design we will be focusing on keeping our image as minimal as possible in order to ensure the end user is able to utilize as much of the raw system resources as possible. In order to achieve this, we will be limiting our language usage to C/C++ for the software processes and the custom user programs and a minimal Flask based framework for the web and UI component. Additionally we will be working off a minimal Debian/Angstrom image. With the end product likely having a custom embedded linux solution.  Finally, our focus is always going to be first on providing ease of access with the end user and building up how they interface with the board in order to make our product as accessible to a wider audience as possible.


### Definitions, acronyms, and abbreviations



*   UPM: UPM is a high level library that works in conjunction with MRAA to provide packages/modules to manage a variety of hardware.
*   MRAA: A low level library for interfacing with I/O pins on the beaglebone and other popular commercial boards.
*   Linux Distribution (Distro): An operating system made from a software collection that is based upon the Linux kernel and, often, a package management system.   
*   Angular: A client-side web framework used for building mobile and desktop web applications with Typescript.
*   Flask: A lightweight, micro web, server-side framework written in python to handle various HTTP server related requests and responses.
*   Flutter: A mobile app framework used to build native-looking Android and iOS apps coded in Dart.
*   IoT: A network of physical objects that are embedded with sensors, software and other technologies to exchange data with other connected devices. (Internet of Things).
*   GPIO / I/O: General purpose input/output pins whose values consist of a high or low voltage setting that can then be programmed with software.
*   Hobbyist Programmer: A consumer who spends 10 or more hours a month programming as a hobby and creating “cool” embedded gizmos and gadgets for their home.
*   UART: Universal Asynchronous Receiver/Transmitter (for asynchronous serial communication)
*   PWM: A way to get analog results with a digital transmitter. Otherwise known as Pulse Width Modulation.


### 


### References



*   [MRAA/UPM](https://wiki.up-community.org/MRAA/UPM)
*   [Runs Multiple User Defined Programs](#bookmark=id.wkbud28gqlwc)
*   [BeagleBone Green Wireless Wiki Page](https://wiki.seeedstudio.com/BeagleBone_Green_Wireless)
*   [Wireless IEEE 802.11 Standard](https://www.ieee802.org/11/)


### System Overview

		The system provided will be a prototype based on the BeagleBone Green Wireless development hardware which will be using a fully fledged UNIX based operating system. The end product will be a complete hardware-based solution such that we can package everything up in our device and sell it as a physical product. Ideally, after prototyping, we would create a custom PCB and provide a custom UNIX image which would include the minimum specifications to meet our project goals in order to reduce the final consumer price. However, scope limitations dictate that we should simply focus on creating a system prototype using the BeagleBone and at the end estimating the consumer model price.

		The core capability for our system’s design is running multiple, single purpose embedded programs, as mentioned previously. However, additional capabilities are required in order to address the user-machine interfacing. Such capabilities would be satisfied through implementing a pin managing service which makes requesting and utilizing pins on the board seamless and streamlined while preventing any sort of inter-process conflict. To supplement the pin management service, a web interface will be used that makes assignment easy and intuitive. Additionally, a library and/or environment to create said embedded programs will be required. We seek to provide the user with a good development environment and tools in order to create the embedded programs they want. Wireless pin access will also be supported, which would help reduce surrounding clutter on the device and make it more versatile in what the device is able to accomplish. Finally, if our interface is sufficient, we will return to development on program management in order to optimize how the user defined programs are running to increase the overall operational efficiency of the board.


# System Description

The following block diagram illustrates the organization of our overall proposed design:



<p id="gdcalert1" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image1.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert2">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image1.png "image_tooltip")



## **Figure 1 -** The Hobby Hub System consists of 3 major components. The software package is the main aspect of our design, and includes a custom web service, program manager, and pin manager for seamless running. The user interacts with our program via our website user interface. Our hardware components on the BeagleBone increase the I/O and enable wireless pin usage.


## Major system capabilities / functional requirements


### Runs multiple user defined programs (Linux distro with Systemd service / custom Linux distro)

The core purpose of our device is to provide a mechanism that will streamline creating multipurpose embedded programs. To reduce the complexity we have decided the best way to do this is by creating a product which allows the user to compartmentalize their program into many smaller and easier to manage single purpose programs. The top priority feature is to provide a device which simultaneously runs multiple user defined embedded programs.

The feasibility of running multiple programs at once is not actually hard to do on a basic level. However, part of our stretch goals include managing the system resource utilization for each program and ensuring they are all being run in an efficient manner. With these end goals in mind the feasibility becomes quite a bit more difficult since this will involve tinkering with how the OS processes the programs rather than just telling it to run them. Despite this, we expect some measure of additional program management will be implemented but only further prototyping will signify to what degree is possible.

As this feature is core to the design the risk is extremely low. There are no major issues associated with the feature that would cause concern or financial loss in the long run. Additionally, in the conceptual stage with this feature being the product focus, research was already taken to ensure no major ideological, safety, and health issues are posed by the idea. And furthermore, if this feature is not implemented there will not be much of a purpose for the device in the first place. Further considerations are made towards I/O in regards to running multiple user defined programs under “Interfacing with the system”.


### Custom Pin Manager

A key feature of this device will be the custom pin manager. Since our goal is to create a streamlined and stress free way to run multiple single purpose embedded projects on one device, the need for optimization is crucial. This means that the custom pin manager feature is critical to the overall project because it will abstract the pin assignment and pin management to a common place in order to make it easier to maintain and provide the least number of pins that are necessary for a specific single purpose program. Specifically, you might be writing several programs that each require four or five GPIO pins and by the time you’ve written the fifth program it may be a struggle to recall which of the pins you’ve already used since each program is independent of one another and if a pin were re-assigned it may cause interprocess conflicts. With a pin manager however, this would provide a high level overview and make it easier to maintain which programs were using which pins. This endeavour is rather ambitious, because there are a multitude of variables that need to be considered when optimizing a program, because it needs to be broken down line by line. Also, everyone has their own style of writing code and there are multiple methods and approaches to arriving at the same outcome. This means that it is not possible to make all projects perfectly optimized; however, the goal is to get it to a degree that is better than what an average hobbyist would be capable of. Also, in making a custom pin manager, this means that our program would be constantly aware of the pins that are being utilized such that it could save system resources by turning off unused pins which could have an impact on the overall system performance. 

When trying to achieve a device that is so encompassing such as this, there are numerous risks. One of the major risks that we could run into involves spending too much time attempting to optimize the pin management to an even finer degree. This is a risk because it could spiral out of control and we could fall into a rabbit hole where we have spent too much time fine tuning this one individual feature without giving enough consideration to other key features or even the stretch goals. Another risk we face is creating a pin manager that underperforms and therefore is underutilized by the end user. This would mean that we have poured significant resources into a feature that is essentially useless to the end user. It is key when prototyping the design that we can achieve optimization that is substantial enough to justify its existence and the effort that went into making it, without draining all of our time and attention from other features and components. 

In terms of bringing this idea to life, the leads on the functionality of this feature will most likely be Draven and Rock as they are the most proficient at working with embedded devices and they will likely be assisted by the other members of the group when it comes to writing the code and working out the logistics of the algorithm required to optimize the pin assignment. 


### 


### Library to Interface with BeagleBone I/O

To be able to manage the pins effectively, we will need access to a library for interfacing with the BeagleBone Green Wireless development board. Luckily, the board comes with the [MRAA/UPM](https://wiki.up-community.org/MRAA/UPM) to easily work with the pins. Although a simple wrapper in itself, we could provide another wrapper to make it easier for a user to get started. The best aspect of this library is it allows the users to write in Java, JavaScript, and Python, so they aren’t stuck with C/C++, broadening our audience. This library would be used on the backend to efficiently manage the pins used by each program. Getting this working is highly feasible and low risk due to the amount of work already done to build these libraries in the first place.

Another route to take is to completely write our own drivers from the ground up. This may give us more control, both in the backend and how we present to the users, but it is risky, since this is a high priority requirement, and is not very feasible due to the amount of work required to develop a library for the board.


### Environment for creating single purpose user defined programs

Once multiple programs are able to be run concurrently, and have their pins managed appropriately, the next step is to have an environment the user can actually develop their programs in. This is a critical requirement to have a functioning product.

At a basic level, this can simply be the user using their preferred text editor/IDE and the use a command line script that we develop and is shipped with our project. Our script would take their files, packaging them in the individual programs they want to run, then setting them up to run concurrently using our core platform (see [Runs Multiple User Defined Programs](#bookmark=id.wkbud28gqlwc)). Our script would also take a JSON file of their pin mappings, that our core platform would efficiently manage as well. This is very feasible to achieve, and low risk.

Taking it a step further, we could develop a graphical user interface (GUI) that would allow a less technical-savvy user to drag and drop their files and select pins all inside a guided GUI process. This will likely be more challenging to implement, but may be a great upgrade and inclusive to a more diverse group of users.

This is both an input requirement, as well as an accessibility requirement.


### Web and mobile app remotely interfacing with BeagleBone development board

Once we finish the fundamentals of our project with the operating system and hardware, we want to allow users to be able to easily organize, view, or understand what is happening with user defined programs that exist on the BeagleBone Green Wireless development board.  First, we will need to connect the board to the a LAN wireless connection using the board's WiFi 802.11 b/g/n 2.4 GHz ethernet capabilities.  There is almost no risk here in connecting the development board to a wireless network unless the board itself is broken.  However, this aspect of this project capability is essential in order to allow for a simple, easy-to-use user interface for the average hobbyist programmer. 

Secondly, we have to choose a server-side web framework to handle HTTP requests. We will be choosing Flask, Django, ASP.NET, web2py, or Express.js purely based on the size, RAM consumption, and ease of usability for developers  Most likely, based on our preference of using modern Python as the server-side language, we will be using the microweb, lightweight, WSGI, server-side, framework called Flask.  We are choosing Flask because it is lightweight and it is a web framework interface that is written in Python.  The only risks involved with having a web server on the board is the size of the framework and how much RAM the framework needs in order to run the web server.  

Thirdly, we will choose a client-side web framework in order to create a web UI that will update the user about all that is happening on the BeagleBone board based primarily on their user-defined programs.  The web UI will contain a vast number of signals, processes, and graphics to help the user examine what is happening on the board as well as an easy way to upload their programs.  We will most likely be using Angular as our client-side framework because our team is fairly familiar with it.  The web interface will allow users to swap between which programs are running on the board and provide an easy way to graphically view our custom pin manager software.

Lastly, as one of our stretch goals, we will be creating a mobile app that will be able to interface with the BeagleBone dev board similarly to our web UI.  We will most likely be using an Ionic mobile app framework because we are familiar with the framework and how to configure it.  This app would allow users to control which program is loaded onto their board, starting and stopping the execution of their user-defined programs


### Wireless I/O Pins

The BeagleBone Green Wireless comes equipped with (2) x 46 pin headers, Bluetooth, and WiFi capabilities. Wireless I/O pins as a system capability seek to, at its core, extend the input/output capabilities of our device. Providing different ways for users and their devices to connect to the board makes our design more accessible.

This system capability is of low priority and low criticality from the perspective of the user as well as the system itself. This system capability can be considered a non-vital yet useful and desirable feature. No other feature of this system requires wireless I/O pins in order to function properly but features such as running multiple user defined programs simultaneously would benefit from it due to increased I/O capacity and therefore potentially increased program capacity. Beyond that, maintaining an entirely wireless network of devices would allow users to easily replace devices being controlled by the board.

Under our current proposed design, our thoughts were to include some form of breadboard or hat to the (2) x 46 pin headers. From there, we are looking to use the WiFi/Bluetooth capabilities of our board to communicate wirelessly with other wireless capable devices. These signals would tell the “hat” which pins to activate in order to communicate data between our board and the secondary board. The reason for this is because this would allow for the two boards to be spaced a substantial distance apart without having to run a cable to the pins between them. Further considerations will need to be made regarding what specific hardware will be necessary, but the goal of this concept is to reduce the clutter of direct wiring as well as extend the range at which other devices in a user’s system may be placed physically.

Wireless communications such as Bluetooth and WiFi are bound by IEEE standards 802.15 and 802.11 respectively. There is always risk of interference when utilizing wireless communications but with the application of these standards, we can minimize that risk. Attempting to implement wireless I/O capabilities may introduce error into our source code due to increased complexity which poses an entirely manageable risk. The risk of interference may pose a threat to the reliability of the system as one program may depend on very consistent I/O from pins which are facing interference due to the wireless operations of the other programs running. Overall, the risk in implementing wireless communications may be mitigated through managing the complexity and following the applicable standards.


### Custom Program Manager

The last capability that will be worked on after all else is complete is a modified or custom program manager. Ideally, instead of just having the Linux OS manage each custom user process, we would like to improve it so that each program will get the maximum resource allocation in order to meet the most precise real time deadlines and increase the overall performance of the user programs. In the first stages this will likely just include unequal resource distribution between programs such that maybe the user could define program X gets 20% of the CPU, program Y gets 30%, and program Z gets 50%. This will allow the user some level of control over the system resources. However, in the long run, in addition to resource allocation, we would like to also modify the Linux “completely fair” scheduler in order  to bump to priorities of user programs dynamically where extra resources are needed/ can be cut.

The reason this is the last priority is primarily because custom scheduler work is very difficult and could be a project all by itself and because its not required base functionality and there would only be a noticeable difference when many programs were executing simultaneously, all with hard real time requirements. Therefore, the combination of difficulty, time, and impact on the final product all dictate that it’s a stretch goal that will only be worked on after all the other goals are first completed.

Finally, the risk associated with modifying the scheduler is extremely high. Since it will be difficult to fully test our modifications in every scenario and if the scheduler ever breaks, it’s likely that the device would be bricked for the end user. Unable to be fixed without serious repair. This associated high risk is another large factor in why this goal is best saved for last.


## System operating conditions


### Political / Legal

In order to validate the legality of our design and our project we decided to look into current patents for a device that is similar to what we envision. After searching through and reading a summary of hundreds of patents, there was only one that came close to the device we are creating (patent No. 9974014). The key differences that ensure we are not infringing on this patent owner’s rights is that the patent deals with an IoT device interfacing with other IoT devices across a WAN. Our Hobby Hub is not directly designed to be used with IoT devices and even if we do reach our stretch goals of wireless communication, it’ll be on a LAN. Therefore we can not be held legally responsible for breaking patent laws. 

We also went ahead and looked into patents regarding the wireless GPIO concept to ensure that we weren’t going to infringe on any patents by employing methods similar to a patented idea and after hours of research I couldn’t find any patents detailing anything close to this concept.  


### Market

The system will match the consumers needs because it will give them an alternative to buying multiple embedded boards for a single purpose use. This will appeal to consumers because they get the benefit of multiple boards and an easy to use interface for a price that is slightly more expensive than a single use board. This also ensures future proofing because if they get our board instead of a single use board then they can add more programs whenever they like instead of needing to wait and figure out a new single use board. 

In order to most effectively market our device we would need to target segments of the population that have a fascination with electronic devices, computers, and programming. We would need to get our boards into wholesale sellers like Best Buy and MicroCenter to name a few. Our online sales could be handled through Amazon as this would take care of our distribution for online purchases. As for getting this product recognized the best ways would be through search engine optimization, because as people search for ways to do simple tasks with a device that they can control themselves they will be pointed to our product. Another avenue would be to send our device to tech youtubers who do reviews for the latest technologies and tutorials for how to use an embedded device to fulfill a certain task. 

In our market segment there is not a single competitor that offers a device even similar to this because it would undermine their sales since it would mean that people would no longer be buying multiple single use boards. This means that if we come into this market we should have a competitive edge as our product would appear more appealing than the established brands. If we patent our design and our features then they won’t even be able to roll out a similar product to compete with us. 


### Standards and technical policies

Standards and policies that we need to ensure get seen through have to deal with user privacy and data. Since we will be having access to individual programs so that they can swap through multiple programs on the fly while not having to be at their computer, we need to make sure that those files are safe. We also need to make sure we test our hardware in various environments to ensure that it functions properly in both reasonable and extreme conditions. Since we are using the BeagleBone Green board we already have their testing data to go off of. 


### Cultural

As a society we have become more and more dependent and integrative of technology in our daily lives as it has made many things more simple and more convenient. For this reason many people are becoming more interested in technology and pursuing to better educate themselves in it. This means that the number of hobbyist programmers and individuals interested in making their own gadgets to simplify a task in their lives is growing. This means that our product should see success and as time passes it’ll just mean that the market space is growing and more and more people will become interested in it as well. Therefore this isn’t a product that will merely age out with time, but rather see more success with age and innovation. 


## Major system constraints

Our product has a few system constraints that are important to note.  Overall, our Hobby Hub system constraints are summed up by the limitations of our selected breadboard: BeagleBone Green Wireless.  Some of the BeagleBone Green Wireless development board constraints are 512MB of DDR3 Ram, 65 I/O pins, and 4GB of flash memory. For more information on the BeagleBone Green Wireless Board constraints view the BeagleBone Green Wireless wiki page.


## System assumptions and dependencies 

The Hobby Hub has some assumptions in order to use the product properly.  We are assuming the user using our product has access to a laptop to communicate and power the board. Without a laptop, the user will not be able to upload programs to the BeagleBone board or power the board.  The user also must have access to a WiFi router to connect the BeagleBone to the internet in order to allow our client-side web interface to communicate with it.  Without an internet connection, the user will have to upload it manually using other means.  This product does not come with any additional hardware to connect to its BeagleBone I/O pins.  The user will have to provide their own additional hardware to interface with the development board. 


## Intended environment

The product’s intended environment would be meant for a hobbyist programmer’s home. Our device could be used as a smart home device that would be able to connect to the internet to control other hardware connected to the board wirelessly or physically.  The product will be able to withstand normal room temperatures of around 0 to 75 degrees hence by the BeagleBone Green Wireless Development Board Wiki page.  


## Example operational scenarios 

Some operational scenarios of this product would be to use our device as a smart house device that can connect to multiple different hardware components across the home. The Hobby Hub would then be able to use our web UI or our mobile app UI to control the differing hardware components.


# Interfacing with the system


## System Inputs & Outputs


### User defined software

User defined programs can be considered the primary factor driving usage of the system’s input and output capabilities. As acknowledged under the “System Description” section of this report, the purpose of this board is to provide easy to use tools that extend the reach of the average hobbyist programmer. Part of this pursuit is to provide multiple ways for users to provide input from their programs to the system and vice versa.

An example of input from a user defined program may include selection of necessary I/O pins from our pin manager feature. Additionally, the user may have a USB compatible device plugged into the system that is then being controlled via signals received on previously reserved I/O pins.

The output of the system in the case of user defined software is a synchronized environment for multiple programs to run simultaneously with optimized I/O and wireless capabilities. With only the software in mind, a user could in some way control a display device connected to the board, from which the user could physically output text or data. Other forms of output are possible via devices such as speakers, LEDs, or servos depending on the user’s supporting system of devices.

When looking at our system as a whole, the limits our users face in terms of I/O will be defined by how far we can extend the current I/O capabilities of the BeagleBone Green Wireless. The further we extend the I/O of the system, the more complex, diverse, and numerous the systems a user can implement by allowing a larger number of devices or standalone devices that simply require large amounts of I/O.


### microSD Card Slot

A microSD card slot provides the opportunity for us to connect a small chip as a fast unit of memory that can provide significant space.

In terms of embedded boards, a microSD card can be useful for providing a custom image to the board in a short amount of time.

For this system, the microSD card / slot will likely not be used for any type of output.


### GPIO pins

The BeagleBone Green Wireless comes with (2) x 46 pin headers, allowing users to connect a large number of devices using physical cables. We plan to extend these I/O pins to be accessible wirelessly, extending the overall wireless I/O available to a user's potential system of multiple devices.

Of the 92 total pins, 8 are designated for pulse width modulation (PWM), 4 are designated for timers, 7 are designated as analog inputs, 2 are I2C ports, and 2 are SPI ports. Beyond that, 5 UARTs are present yet only 4 of them are configurable as the remaining one is transmit only. Out of all pins present, 65 of them are considered to be digital I/O pins with 8 different modes and interrupt capable. Based on provided pin layouts for the board, 42 of these digital I/O pins are considered to be GPIO pins.

The usage of each GPIO pin can be defined by its mode. As mentioned previously, with 8 different modes, there are several functions to each pin depending on the configuration defined by the user’s programs. All pins provide the same physical function of digital I/O while the system will internally manage the pins required by the user defined software. In general, we can consider GPIO ports to be managed, multifunctional digital inputs and outputs (excluding pins equipped for analog specifically).


### Grove connectors

The BeagleBone Green Wireless has (2) x Grove connectors. One connector is designated for I2C while the other is designated for UART. Grove connectors in particular are designed to be a modular, standardized connector prototyping system. There are several Grove compatible devices such as accelerometers, compasses, and temperature sensors that can extend the capabilities of user defined programs even further.

Depending on the device connected, grove connectors could serve as inputs or outputs of the system. If a temperature sensor were attached to the board through the I2C port while a separate wifi transceiver were attached through the UART port then the sensor would serve as only an input while the transceiver would serve as both an input and an output.


### Wireless communications


## Bluetooth

Bluetooth provides a wireless standard (IEEE 802.15) which is used for data connections between mobile devices over short distances. Devices connect using radio waves from 2.402 GHz  to 2.480 GHz, establishing personal area networks. In terms of bluetooth usage on our board, this can be considered both an input and an output depending on the user defined software. There are a number of bluetooth capable devices in both the consumer and hobbyist market, allowing the user to expand the variety of devices they can incorporate into their potential system of devices.


## 


## Wi-Fi

Wi-Fi is a family of wireless network protocols backed by a family of standards (IEEE 802.11) which is used for maintaining local area networks and enabling internet access to the general consumer. In the case of our system, Wi-Fi enables users and devices to connect to the board wirelessly. Similar to Bluetooth, this type of wireless connectivity expands the range of devices that can be integrated into a user’s potential system of devices. Beyond that, Wi-Fi allows a degree of control over the board itself that Bluetooth otherwise could not provide.


## Web Server 

We will be using a Web Server to allow communications between the BeagleBone board and the web user interface.  Our system will be using Flask as our server-side framework, Angular as our client-side framework, and Flutter as our mobile-app framework.  Our system will be using these frameworks on these 3 different mediums in order to update the user on which GPIO pins are being used, user code has compiled correctly, and how to choose which programs are running on the board.  


# System capabilities, conditions, and constraints


## Physical

The physical construction of our device consists of the BeagleBone Green Wireless along with any other hardware peripherals that the user of the system adds. The following graphic was taken from Seeed Studio’s wiki page:



<p id="gdcalert2" ><span style="color: red; font-weight: bold">>>>>>  gd2md-html alert: inline image link here (to images/image2.png). Store image on your image server and adjust path/filename/extension if necessary. </span><br>(<a href="#">Back to top</a>)(<a href="#gdcalert3">Next alert</a>)<br><span style="color: red; font-weight: bold">>>>>> </span></p>


![alt_text](images/image2.png "image_tooltip")



## **Figure 2 -** Hardware Overview of BeagleBone Green Wireless Development Board. It comes with multiple GPIO pins for users to take advantage of in their projects. It also includes wireless and bluetooth functionality.


### Processor: AM335x 1GHz ARM® Cortex-A8



*   512MB DDR3 RAM
*   4GB 8-bit eMMC on-board flash storage
*   3D graphics accelerator
*   NEON floating-point accelerator
*   2x PRU 32-bit microcontrollers


### Connectivity



*   USB client for power & communications
*   USB host with 4-port hub
*   WiFi 802.11 b/g/n 2.4GHz
*   Bluetooth 4.1 with BLE
*   2x 46 pin headers
*   2x Grove connectors (I2C and UART)


### Software Compatibility



*   Debian
*   Android
*   Ubuntu
*   Cloud9 IDE on Node.js w/ BoneScript library
*   plus much more

The system will need to be plugged in via the 5V microUSB jack for power. There should also be sufficient network bandwidth available when making use of the wireless features.


## Performance

The system shall be performant while running up to 5 concurrent programs. Performance after that is undefined but should be viable as long as the needed memory doesn’t exceed the physical constraints. The total system resources using The Hobby Hub shall not be 10% more than the total resources of each user program combined. This is due to managing CPU time and pins, but also shared hardware devices, interrupts, and power. The minimum total life expectancy for the product is 1 year, with a typical session duration of 5-10 days.


## Security

To use our program, the user will need to log in with an encrypted password. Once the system is up and running, foreign entities will not be able to access the running code, nor interrupt the program, without the login credentials. Of course, there are physical limitations to this such as direct access to pins and a reset button, that the user will be responsible for. A log of all login activity plus user interaction activity will be available. Most recent data will be stored on the device in the event that the user lost connection to the board in order to recover that information.
