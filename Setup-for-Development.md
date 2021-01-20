** these setup instructions are subject to change as a dedicated development environment is ideal but likely out of the scope of this project.
## Development Instructions Rev 1.0 ~~
1. Connect the hobby hub via provided USB cable to your development computer. It will take aproximatly 3 minutes to boot before you can connect to the board. The Bluetooth light being on is a good indicator on when it is almost finished booting up.
2. Download VS Code: https://code.visualstudio.com/download and get the following extensions

![extensions image](https://github.com/Senior-Design-0x07/the-hobby-hub/blob/user-dev/docs/vscode-setup/ssh-extensions-1.PNG)

3. In VS Code Press F1 to open the command interface and run the Remote-SSH: Open SSH Host... command.
4. Add new ssh host: `dev@192.168.7.2`
5. Then select which ssh configuration file to edit. Recommended: `C:\Users\user\.ssh\config`
6. Now you should be able to Press F1 to open the command interface and run Remote-SSH: Open SSH Host... to see the IP address `192.168.7.2` as one of the options.

![select remote](https://github.com/Senior-Design-0x07/the-hobby-hub/blob/user-dev/docs/vscode-setup/select-remote-2.PNG)

Note: After selecting the IP address, you should get a new pop-up window that's trying to connect to that remote. Again at this point ensure the hobby hub is connected and has booted up fully otherwise it may have trouble connecting. A common error at this point is to see "Could not establish connection to 'device': connection cancelled." If you get this error, just try closing out of the window and restarting the ssh session from step 5.
7. In the new window, you should see a command window prompting you for the operating system. Chose Linux and if asked to continue say "continue".

![select platform](https://github.com/Senior-Design-0x07/the-hobby-hub/blob/user-dev/docs/vscode-setup/select-platform-3.PNG)

8. Finally you'll be prompted for the password. for which the password is the same as the user; `dev` . The process will then connect. this may take awhile.
9. Then it will ask you to open a folder. select the default and press ok. Congratulations you then successfully have access to the board! 

![connected image](https://github.com/Senior-Design-0x07/the-hobby-hub/blob/user-dev/docs/vscode-setup/connected-4.PNG)

