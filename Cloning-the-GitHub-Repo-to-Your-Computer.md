## [In order to perform this section, the Windows Programs Installation and Setup should be completed.](https://github.com/balkshamster/looperlands/wiki/Windows-Program-Installations-and-Setup) 

***

* In order to clone the repo to your machine, you need to establish a secure connect with GitHub. The first step to do this, is to create an SSH key pair to link GitHub to your WSL Ubuntu instance using VS Code.
     * SSH is short for Secure Shell. The key pair you will create will essentially act as a password but are much more secure due to their use of a cryptographic algorithm. 
     * There is usually a public key and a private key. These are very similar to how crypto wallets work. The public key is shared between your machine and the server to encrypt communication and the private key should be kept secure which allows for the decryption of messages. Public keys should only be trusted from secure sources. In this case, you are the one creating the public key to communicate with your GitHub account securely.

## Configure SSH Keys for GitHub and WSL/Ubuntu

* Type the following command into WSL/Ubuntu through VS Code to generate the SSH key pair.
     * The email address used here is the one you used to sign up for GitHub.
     * Be sure the keep the quotations in the command.
     * For the passphrase, just press "Enter" to keep it empty.
     * This command will be using the "ed25519" public-key encryption system for generating your keys.

> ssh-keygen -t ed25519 -C "your_email@example.com"

* If done correctly, you should see a message that your public key has been saved in some directory on your computer within WSL/Ubuntu. It should show the key fingerprint and a randomart image for the key and be ready for your next command.
*  Now, start the SSH Agent on Ubuntu by typing the following command. It should display the process ID (PID) if the SSH agent started correctly.

> eval "$(ssh-agent -s)"

* Now you need to add the SSH key you created a minute ago, to the SSH agent that you just started by typing the following command. It will say that the "Identity added" upon successful completion

> ssh-add ~/.ssh/id_ed25519

* Next, type the following command to display your public key. Your username should be in place of <your_username> (EXCLUDE the <> characters from your command below). This is the username you setup for Ubuntu during the installation and should be displayed at the start of each line.
     * If your name says "root" instead of something else, your username wasn't configured. See (link not setup yet) to fix this.

> cat /home/<your_username>/.ssh/id_ed25519.pub

* It should display your public key and email address. Highlight and copy that row with "CTRL C".
     * You can paste this into a text document temporarily if you want, or you can just re-copy the key from terminal as long as you don't close VS Code.

* Return to GitHub.

* Near the upper-right corner of GitHub, click the drop-down menu for your account, and then select "Settings".

On the left side of the screen, select "SSH and GPG keys" and then near the upper-right corner click the green button that says "New SSH key".

* On the new window, enter a name/title for your key. Paste the copied public key you just made into the "key" box, and then click the green "Add SSH key" button.
     * The key name should indicate that it's for LooperLand such as "LooperLand Key".

* Once added to GitHub, you should now see the newly created key. Now you're ready to clone the repo to your computer.

## Clone the GitHub Repo to Your Computer using VS Code

* After setting up your secure connection to GitHub through SSH, you are able to clone the LooperLands repo to your computer using WSL/Ubuntu. 

* First, double-check that the GitHub URL to the LoopQuest repo is the same as what is listed below:
> https://github.com/balkshamster/looperlands.git

* You can do this by clicking "looperlands" next to balkshamster in the top-left corner of the screen. Then make sure you're in your test branch that you created earlier, this should be in a drop-down menu, just below the "balkshamster/looperlands" link you just clicked. Next, click the green "Code" button, then make sure you're in the "Local" tab just below that, click "HTTPS".

* Verify the URL matches the one above and the one listed in the next command.

* Within Ubuntu in VS Code, type the following command and press enter:
> git clone https://github.com/balkshamster/looperlands.git

* You should see a message appear in the Ubuntu terminal stating that it's "cloning into 'looperlands'... and a pop-up message should appear to allow the extension to sign in. Click "Allow" on this message.

* You may also get another pop-up within VS Code asking you to Authorize GitHub for VS Code. Select "Authorize" here.

* VS Code will redirect you to GitHub which may request you sign in again, after signing in, you will see a message pop-up asking you to "Always allow https://vscode.dev to open vscode links". Check the checkbox next to that, then select "Open Link".

* Back in VS Code, you should see another pop-up asking you to "Allow an extension to open this URI?" for GitHub Authentication. Check the "Don't ask again for this extension box and click "Open".

* After this is complete, you should see Ubuntu close the LooperLands repo files.

* You should see it copied a folder named "looperlands" by typing the following command (lower-case LS).
> ls

* Next, you can change into the looperlands directory and view the contents of the folder to ensure that they match up with the files you see on GitHub. To do this, type the following two commands:
> cd looperlands/

> ls

* Next, click the "Explorer" box near the top-left corner of VS Code. Then click the blue "Open Folder" button that appears near it, "looperlands" from the drop-down/menu in the middle of VS Code, and then the blue "OK" button.
     * Explorer should be an icon that looks like two papers stacked on top of one another. You can mouse over the icons to see what they are called.

* In the window that pops up, click the checkbox next to "Trust the authors..." and then select the "Yes, I trust the authors" button.

* The files should now show on the left-side of the screen under "Explorer". As with the "ls" command entered earlier, these files will match up with the files on GitHub but VS Code will allow for easier viewing and editing of the code.

***

### [Continue to Building a Local LooperLands Environment and Starting a Session](https://github.com/balkshamster/looperlands/wiki/Building-a-Local-LooperLands-Environment-and-Start-a-Session)