# **Official Document Located Here** -->[Project Proposal](https://docs.google.com/document/d/17n78rtXKTvZq8xfOlUBDGdFQxhq_9SoPycZeSPepCq4/edit#heading=h.3dd85om4arwn) <br>

### Senior Design Team 0x07
**Rock Boynton**<br>
**Draven Schilling**<br>
**Andy Iliescu**<br>
**Anthony Bartman**<br>
**Declan Bruce**<br>
**The Hobby Hub**<br>
**September 18, 2020**<br>
# Overview
There has never been more interest in hobbyist embedded projects than in the twenty-first century. With companies such as Arduino and Texas Instruments making it easier than ever to create, test, and publish embedded electronics projects, it’s not surprising that individuals are seeking out these fun development boards. Fortunately, the most common barrier to entry, the cost of a microcontroller, has decreased over time, thus making it a more affordable hobby. However, what about the hobbyists who want to build many different projects without needing to have a separate board for each? Currently, if you want to automate your entire home experience, you need a degree in engineering to write efficient multi-purpose large scale programs that require a network of multiple embedded boards. This is not only a challenging task but multiple embedded boards can still add up to a significant cost quickly. These issues for hobbyists are what our project seeks to address.
 “The Hobby Hub” embedded hub device would provide an easy-to-use interface where you could upload multiple, single-task, easy-to-write programs which would all run concurrently. The hub would then ideally provide pin and task management for the hobbyist programmer all wrapped up in a single embedded board software package. This makes large scale, multi-program development both significantly easier and cheaper for the hobbyist programmer.

# Project Use Cases
* The Hobby Hub is useful for regulating the temperature of a room while also turning the AC and/or ceiling fans on or off based on the measured temperature. 
* The Hobby Hub is useful in an hobbyist-automated kitchen environment which could be managing a variety of programs such as servos for your coffee maker which make coffee for you, your toaster getting pressed down and automatically toasted, automatic orange juice dispenser and triggers your dishwasher on an automatic cycle.

# Goals
1. Find a development board to support the embedded hub device and create the OS/interface to support multiple, custom user programs. This gets us started.
2. Work on pin mapping and more autonomous management, such that the custom programs can have a better interface for pin assignment and avoid pin conflicts in order to get the most efficient device input/output from the embedded boards.
3. Improve the task management such that the user-uploaded programs will be run as efficiently as possible. We want to create a smooth user experience that is also extensive.

### Stretch Goals
4. Increased I/O and processing power to accommodate the nature of the project which promotes running tons of programs with many connections on one single device. This may include modifying the board to include a massively larger amount of I/O. It may also include networking of multiple embedded boards to have more modular processing power and increased I/O. 
5. Support wireless device communications. This would likely include modifying the board and wireless dongles to transmit basic GPIO/PWM signals wirelessly and this would be useful to reduce the clutter surrounding the embedded hub and negate the need for having wires running everywhere to allow the hub to operate remote devices in a radius. 

This project will primarily include embedded and operating system related work. As a team of only computer engineering students, we gravitated towards a project of this nature due to its relationship with our curriculum. Further related work on scheduling algorithms, process management, object oriented programming (C/C++, Python, and more) will also be required. Additionally, the project will be hosted on a website, which can be developed by several of us who have taken web development courses or studied on our own time.

# Market Analysis
### Target Audience
Our desired target is hobbyist programmers.
### Similar/Competing Products
Some similar products include Arduino, Raspberry Pi, Texas Instruments, STMicroelectronics, Parallax, and many other developer-grade microcontrollers & mini-computers. None of these companies however have a stand alone device that comes with software that can support running concurrent embedded projects with a clean and easy-to-use UI.
### Market Revenue Estimate
The estimated revenue for the hobby electronics is US$81.016m in 2020 and has been rising every year according to https://www.statista.com/outlook/248/109/toys-hobby-diy/united-states

# Standards
The following are some standards in the that may apply when developing The Hobby Hub
### IEEE 802.11 (Wifi) 
This networking standard has been used for LAN protocols that specify how the MAC address and physical layer protocols implement a wireless local area network (WLAN) with differing frequencies.
### Bluetooth Low Energy (BLE)
This standard has been modified and updated from the classic bluetooth protocol in order to reduce power consumption and cost while maintaining a similar communication range.  Many mobile operating systems support the Bluetooth Low Energy standard.
### California Senate Bill 327 (SB-327) 
This bill is the only legislative policy in place for IoT devices in the world. According to Legislative Counsel's Digest, this Senate Bill states that the manufacturer of any IoT device must equip the device with reasonable security features that can appropriately protect the information acquired by this IoT device.
### DO-178B and MISRA C
These standards define code quality for the avionics and automotive worlds respectively. While we most likely will not be developing any safety-critical systems with this project, it may be smart to review these standards in order to keep our firmware and embedded code clean, reliable, and efficient. It also serves to give us insight on how industrial products are developed and function.

# Project Technologies And Support Facilities
### Required Technology
**Hardware:** A main embedded development board is the most important piece of hardware for which the embedded hub will become. Additional hardware may be required for demonstrating applications for the embedded hub. If we get to our stretch goals we may need hardware for wireless communication.<br>
**Software:** We will likely require some form of base linux distribution and IDEs for development.
### Familiarity with Technology
Our team is confident we will be able to handle the embedded programming, basic task scheduling/management, and configuration/UI component without much support. The hardest portion of this project will be the Linux-OS component. Draven is the only one with any embedded Linux experience so we may need some direction finding OS solutions to our problems. If we have time to consider our stretch goals, we may also need guidance while working towards implementing wireless communication protocols.
### Support needed from MSOE EECS department 
For the purposes of debugging and verifying proper operation of prototype boards, we need access to testing equipment such as an oscilloscope and/or digital multimeter.
### Support needed from MSOE IT department 
No unique server access is required to complete this project, therefore no support is needed from the MSOE IT department.
### Support Needed For Equipment Fabrication
We may need to fabricate a case for the final embedded board. In addition to a case, we may need to modify wireless extension dongles and fabricate our customized components to allow network communication with our embedded devices. All support related to equipment fabrication aligns with certain outlined stretch goals.

# Development Plan 
1. Investigate current consumer available devices to see related solutions (if any). Could this be a completely software related solution? Is it only going to be supported on a few specific devices? If it’s going to involve specific boards, research the best development board to use for prototyping. 
2. Acquire the embedded device and/or software assets that will be used to configure our hub device.
3. Design the core software asset that will allow for drag & drop user defined programs to be uploaded to the embedded hub device and verify programs are being run continuously. 
4. Begin work on high priority assets including optimal resource management for each user defined program and a more seamless user interface for uploading programs and pin management.
5. Dive deep into our lower priority stretch goals such as wireless capabilities,  I/O expansion, and modular processing power attachments and/or embedded device networking/resource sharing. 
