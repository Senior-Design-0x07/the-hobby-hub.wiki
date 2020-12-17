**Week 1(11/30 - 12/11):**
**(Completed Sprint)**
1. Bring up boards with whatever image/starting point we decide
2. Setup git framework for development.
3. Have a web UI framework setup that can send some form of basic information to the board successfully.
4. Create a program manager that will execute multiple programs at once.
5. Have our provided “hobby-hub” services auto start on boot.
6. Create dummy “test-programs” that simulate a user program

**Week 2:**
1. Setup environment for developing user programs remotely (off the device)
2. Create basic pin manager functionality which acts as a middleman between the pin configuration file and the user programs 
3. Web UI has request buttons that can start, pause, and end a running program. 
    a. UI needs to have supported interface
    b. Source needs to support feature

**Week 3:**
1. Create functionality that allows the user to upload (and remove) programs remotely via the web app
    a. Need to be able to display current programs on the board
2. Create an interface for displaying (and editing if applicable) the current pin configuration file on the web ui
3. Integrate pin manager with user library for a seamless end user programming experience

**Week 4:**
1. Allow unequal resource distribution across user uploaded programs.
    a. Interfaced via the web app
    b. Functionally modified in the program manager.
2. Create logging functionality
    a. Library addition to allow user programs and send stuff to a log
    b. Web UI interface to view data from the log
3. Add additional User library support for common features if not already supported (I2C, serial, extra GPIO support, ensuring common libraries are available). 
    a. Create a way for the user to add additional python packages if not already supplied by the board

**Week 5:**
1. Add a terminal on the Web UI which allows the user to execute terminal commands remotely.
2. Wrap up uncompleted features
3. Start hardware stretch goals