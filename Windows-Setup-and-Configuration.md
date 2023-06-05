## [Please review the Setup Prerequisites prior to beginning this setup.](https://github.com/balkshamster/looperlands/wiki/Setup-Prerequisites)

***

## Each of the sections below need completed in the following order.
1. GitHub Setup
2. WSL Installation
3. VS Code Install and Setup
4. Docker Desktop Install and Setup
5. Ubuntu Linux Install and Setup
6. Enable WSL Functionality through Docker Desktop


***

## GitHub Setup
* Sign up for a GitHub account.

* From the GitHub home page (https://github.com/) click "Sign up" in the top right corner.
* Follow GitHub's instructions until you have an active account.
* Sign into GitHub and inform the LooperLands team that you're ready to have access to the LooperLands repo. 
* Once you have access to the repo, you should see it appear inside of GitHub on your main screen after signing in.
* Click on the "LooperLands repo to open it.
* You will want to create your own branch to perform work and testing from. Click on "New Branch" near the top-right corner.
     * In the pop-up window, enter your branch name and ensure that the source is set to "main."
     * Try to make it something clear such as **<your_name>_testing** to differentiate it from all the other branches.
* Once done, click "Create branch".
* You should now see your branch appear under "Your Branches" in the center of the screen.

## WSL Installation
* Open CMD/Command Prompt.
     * Click the search bar in the bottom-left corner near the Start menu.
     * Type "CMD" and either right-click on the Command Prompt App and "Run as administrator" or from the menu on the right, select "Run as administrator".
* In the popup box asking if you want to allow the app to make changes, click "Yes".
* Most likely, WSL is already installed on your machine by default, but just to make sure, in the blank CMD window type the following command and press enter.

> wsl --install

* Type the following command to update WSL to the latest version.

> wsl --update

* You will see "Installing: Windows Subsystem for Linux" in the black CMD window. A User Account Control (UAC) pop-up window should also appear.
     * On the UAC window, click "Yes" to allow this app to make changes.
* You should see the progress of the installation in the black CMD window.
* Once complete, you should see "Windows Subsystem for Linux has been installed".

## Visual Studio (VS) Code Installation & Setup
* Navigate to https://code.visualstudio.com/Download and click the “Download” link.
* Double-click on the downloaded file to start, there's no need to run as an administrator.
* When you're ready, accept the terms of the license agreement, and click "Next."
* On the next two screens, click "Next".
     * The first is the default installation location. You can change this, if you want.
     * The second is the folder it will create. You can change this, if you want.
* On the next window, you can set some options such as adding a desktop icon. Ensure that at the very least, "Register Code as an editor for supported file types" and "Add to PATH (requires shell restart)" are checked. 
     * I would check all options unless you don't want a Desktop shortcut.
* On the last screen, click "Install".
* Once finished, leave the "Launch Visual Studio Code" box checked and click "Finish."
* When VS Code launches, you can close the release notes (1) and you should see a "You have Windows Subsystem for Linux" message in the lower-right corner (2). Go ahead and click "Install" here. 
     * If you don't see this message, click "Extensions" on the left side of the screen. It should be the four squares symbol, hovering over the icons will display their name.
     * In the search bar, type "WSL" and from the search list, select "WSL" which has a blue icon with a penguin and over 19 million downloads.
     * Click "Install" to install the extension.
* Once the WSL extension has been installed, VS Code should take you to the extension’s page and show you that you can Disable or Uninstall the extension.
* Next, in the search bar, type “docker” and click “Install” from one of the two locations presented.
* Like with WSL, it should take you to the extension’s page and show “Disable” or “Uninstall” when the installation is complete.

## Docker Desktop Install & Setup

* Navigate to https://www.docker.com/ and click on the “Download Docker Desktop”.
     * It should automatically determine which version to use for your computer.
* After downloading the appropriate version, right-click and run as Administrator.
* On the UAC pop-up window, click "Yes" to allow this app to make changes.
* A pop-up should appear showing "verifying installation". Once complete, click "OK" to continue.
     * Leave both check boxes checked unless you don't want a desktop icon.
          * Use WSL 2 instead of Hyper-V (recommended)
          * Add shortcut to desktop
* The program will begin unpacking the files and installing the program.
* Once installation is complete, you will see “Installation succeeded” and it will inform you to log out of Windows to complete. Click the button when you are ready for it to sign you out.
* After signing back into the computer, Docker will automatically pop-up with a Service Agreement. You can read the terms of the agreement but is currently free for our use.
     * Click "Accept" when you are ready to accept the terms.
* Once complete, Docker will start but may ask some additional information that you can choose to fill out or just skip to continue.
* It may take a few minutes for Docker to load and during this time, will display "Starting the Docker Engine..." on the window.
* When it's successful and loaded, you should see the home screen.

_Note: Docker Desktop will configure itself to start automatically whenever Windows starts. You can turn this off by opening the Task Manager (CTRL ALT DELETE), then click the "Startup" tab, and then disabling the program from running at startup. You will need to manually start it each time you connect to the local environment._

## Ubuntu Linux Install & Configuration (Through WSL)
_Note: This section will be performed through VS Code using WSL._

* In the lower-left corner of VS Code, click the blue box to open a remote session.
* At the top of the window, you should see the option to "Connect to WSL using Distro...", select that.
* Select, "Install New..."
     * Click here if you don't see the "docker-desktop-date" and "Install New..." options from the menu. (Link not setup yet)
* Select "Ubuntu".
* It should then open a “Terminal” window at the bottom of VS Code and begin installing Ubuntu into WSL. This step will only take a couple of minutes
* It will next ask you to create a username and password for Ubuntu. You may need them later, so use something you will remember.
     * If it doesn't ask you to setup a username and password follow these steps. (Link not setup yet)
* After installation, it will take you to the command line interface (CLI) for WSL.

**_WARNING:_**_There is no graphical user interface for these next steps as you are working directly within the Ubuntu Linux terminal. Ensure all commands are entered correctly as displayed. Commands are case sensitive and copying and pasting may add extra characters, such as a space, be sure to delete them. It may periodically ask you for the password you setup earlier but will store it for a short time after entering it._

* We will want to ensure that Ubuntu is fully updated before we start installing programs into it.
     * Type the following command:

> sudo apt-get update && sudo apt-get upgrade -y

* You will see a lot of text scroll across the CLI indicating that it is updating Ubuntu. If there are no errors at the end, you are good, and it should be asking for the next input.
* Next, install JQ by typing the following command:
> sudo apt-get install jq
      * At the prompt, type 'y' and press enter to start the installation.
* The install should scroll across the screen and ask for the next command, link the update that occurred a minute ago did.
* Install Python 2.7 using the following command. Then type "y" and press enter to install.
> sudo apt-get install python2
* Once complete, and if there are no errors, install node.js using the following command:
> sudo apt-get install -y nodejs

Ubuntu should now be fully setup for your use.


## Enable WSL Functionality Through Docker

* Open Docker Desktop. Click the gear icon near the top right corner. Then click the “General” tab and ensure the “Use the WSL 2 based engine” box is checked. 
* Now, click the “Resources” tab. Then WSL integration, click the slider next to Ubuntu, and then click Apply & Restart.
     * If Ubuntu doesn’t show up, click the “Refresh” button under #3


***

### [Continue to the Cloning the GitHub Repo to Your Computer Section](https://github.com/balkshamster/looperlands/wiki/Cloning-the-GitHub-Repo-to-Your-Computer)