# Overview
The goal of this page is to provide a detailed usage guide on how an end user will be able to interact with program manger. 

The program manager is a feature of the hobby-hub which will allow you to be able to run a collection of multiple user-defined programs all at once! Currently, it has support for running C, C++, and Python files. Any alternative languages are currently unsupported and can cause unreliable behavior. In general, the primary method of interfacing will be done though a Linux command line utility available while remote developing on the board. To access the utility, just type `$hobby-hub` from any context on the device. As a result, you should be greeted with the following menu:

[-h|--help] usage instructions. Help output.<br>
[-r|--restart] restarts the currently running programs.<br>
[-s|--stop] kills the currently running and paused programs.<br>
[-p|--pause] [program_file] pauses the currently running program(s).<br>
[-c|--continue] [program_file] resumes currently paused program(s).<br>
[-l|--list] lists currently running programs.<br>
[-t|--transfer] program_file transfers program to staging directory.<br>
[-z|--remove] program_file stop and remove provided program.<br>
[-d|--debug] program_file temporarily runs provided program file.<br>
[-dr|--dbgResume] terminates debug and resumes state.<br>

The following sections will describe each feature individually.

## help [-h]
Print's the usage menu. This functionality is synonymous with `$hobby-hub`.

## restart [-r]
Kills and restarts all of the currently running, stopped, and paused programs. 

## stop [-s]
Kills all currently running and paused programs. Note, does NOT remove stopped programs in the staging directory. this means stopped programs WILL be restarted upon power off and reboot and/or when the restart parameter is used. 

## pause [-p] [program_file]
Pauses the currently running program(s). If called with just [-p], it will pause ALL currently running programs. Alternatively, if passed in the name of a specific running program it will instead only pause that program. has no effect on already paused or stopped programs. The difference between stop and pause is that paused programs will retain state when they are paused. Therefore after continuing a paused process, it will continue to operate as it had left off. 

## continue [-c] [program_file]
Resumes currently paused program(s). If called with just [-c], it will continue ALL currently paused programs. Alternatively, if passed in the name of a specific paused program it will instead only resume that program. has no effect on stopped or already running programs.

## list [-l]
prints a list of both running and paused programs to the terminal for the user to see. when attempting to manipulate single programs (ie: remove or transfer) use the program names exactly as they appear when they are listed here. 

## transfer [t]
adds a new program to the program manager and automatically starts running said new program. Note: it will make a deep copy of the file you are trying to transfer and add the copy to the staging directory. For usage, say you are in your home directory " `/home/dev` " and you are working on a new program called `monitor_temp.py` that you want to add to the program manager. In this case, you would call `$hobby-hub -t monitor_temp.py` in order to have to program be run under the program manager. Note, if you decide to make changes to `moniter_temp.py`, you will have to first remove the old version of the program from the program manager before re-transferring it again. Alternatively, you could just use debug mode for testing and only send the final revision.  

## remove [-z]
Similar to the transfer capability, remove instead will stop a provided program and remove it from the program manager. After removing, it will no longer be restartable nor will it exist in the staging directory. using the same program name as the transfer example, usage would be as follows: `$hobby-hub -z monitor_temp.py`. Note, it will not allow you to remove programs that don't already exist in the program manager and echo an error letting you know that it failed to find the provided program. You can use `$hobby-hub -l` to view the currently running and paused programs. It can however still be used on programs that are stopped and do not show up in `$hobby-hub -l`. 

## debug [-d]
The idea with debug mode is that it gives you a method to test your program before sending to the program manager. Say you've got a new program that you want to test without the fear of crashing all of the currently running programs, you can use debug mode to pause all of the running programs and execute your new program without interference. To use debug, just go to the file you want to debug, in this example we will again be using `monitor_temp.py`, then run `$hobby-hub -d monitor_temp.py`. When you are in debug mode, none of the other hobby-hub command line utility will work until you exit debug mode. This is to prevent interference with the staged programs and the one being debugged. 

## debug resume [-dr]
This will exit debug mode by stopping the debugged program and resuming all of paused program manager programs. debug resume will only work while in debug mode. If called outside debug mode it will do nothing. 