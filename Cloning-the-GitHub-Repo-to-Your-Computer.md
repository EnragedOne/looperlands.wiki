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

* Next, type the following command to display your public key. Your username should be in place of <your_username>. This is the username you setup for Ubuntu during the installation and should be displayed at the start of each line.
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

## 


***

### [Continue to Building a Local LooperLands Environment and Starting a Session](https://github.com/balkshamster/looperlands/wiki/Building-a-Local-LooperLands-Environment-and-Start-a-Session)