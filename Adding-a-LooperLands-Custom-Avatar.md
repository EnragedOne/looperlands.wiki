Adding files for Avatar creation by WizKing
-	Commands to be executed will be within the brackets <     >, do not type the brackets when executing commands, only if the brackets are within the middle of the syntax.
-	Example 1st execute <git clean –f>, user will only type git clean -f

[START HERE]

1st Open a new terminal utilizing your Ubuntu account visual visual studio code.  
-	This can be done through the pressing <ctrl ><shift><`> keys together simultaneously
-	Or navigate to the top task bar & click <Terminal>  to access a drop down menu, then hit <new terminal>
-	After opening a new terminal, execute <cd looperlands> to change your directory to looperlands
 
2nd execute <git checkout main>  
-	The <git checkout>command is checking out a branch that results in updating the files in the working directory to match the version stored in that branch, and it tells Git to record all new commits on that branch.

3rd execute <git pull>
 
-	The <git pull> command is used to fetch and download content from a remote repository and immediately update the local repository to match that content. For this case, it ensures you have the latest main branch (Note if you are working within a branch & someone updates the main branch w/out your knowledge... you may lose your progress... best to coordinate with Mods before being active)

4th execute <git checkout –b branchname>
 
-	The <git checkout –b> command creates a new branch for you to work within. So for this case, replace the branchname above with something that describes your work…Example If I were creating a New Avatar for the Punk Cyborgs Collection, I would execute a <git checkout –b Punk_Cyborgs>

-	Once executed, a new branch will be created & you will be switched to a (Punk_Cyborgs) named branch.

-	You utilize this new branch you have created so that you can upload your Avatar files (1.png,2.png, 3.png) to the Punk_Cyborgs branch directory where you will later request a Pull from an administrator to merge those files with the (MAIN) branch database

5th execute a <git status>
 
-	The <git status> command displays the state of the working directory and the staging area. It lets you see which changes have been staged, which haven't, and which files aren't being tracked by Git.

-	We will discuss why this is important later on in the guide.

-	You are to execute a <git status> just to ensure you are working from the new branch you just created.

6th execute <cd nft_template)
 
-	This command begins the process of where you add your files for creating your LooperLands Avatar.

-	Locate the folder that you have your 1.png, 2.png, & 3.png stored in. The outputs of each png for Avatar creation must follow 1.png (160x288), 2.png (320x576), & 3.png (480x864). You need only to name each png file as 1.png, 2.png, & 3.png 

7th execute ./add_nft.sh "/mnt/c/Users/kwyat/OneDrive/Desktop/WK_Prod_Studio/Sprites/Punk_Cyborg_400" 0x2bc716999d2ebea388c39b26ed6e66066d98c76412318f7f5e1c92f27f1a434a armor 

(entire command above goes on one line)
 
-	Take the information you have gathered above & replace my example with the "folder path" & NFT_ID long address

-	NOTE: Save the Link or URL to the NFT that your are using. It will greatly speed up the Pull request process for the Admins.

8th Before moving further, we must ensure our files have been staged correctly. 

execute <git status> to ensure no red files are displaying
 
-	if red files are displaying… execute <git add ..>
 
-	<git add ..> will add the red files to the stage

-	then execute <git status> to verify red files are now green
 
-	green files indicate files are now added to the stage

9th execute <git commit –m “describe your reason for commit”>
 
-	<git commit –m provides justification for the changes to the branch

10th execute <git push>
 
-	This pushes your changes to the branch upstream or to the [Head]

-	If you encounter the error below, follow the instructions 
 
-	execute <git push --set-upstream origin branchname>
 
-	if [rejected] occurs...execute <git push –f> to overwrite & take you back to previous step

NOTE: If[rejected] occurs at this step again, this means remanence of a prior version or same copy of <branchname> is not cleared from origin which is the the github.com server. Reference [How to delete a branch on Github.com guide] for more details on how to clear remanence.
11th After a successful step 10, create a (PR) or a Pull Request by <cntrl+clicking> the green boxed link found in the output of the <git push> command you just ran 

12th Step Submit your Pull Request and include in the message the lexplorer link to the NFT you will be using as an Avatar Wallet image to an Administrator for review of the changes. 

Congratulations, you have successfully created your own branch, committed changes to the branch by adding your Avatar PNG’s with specific NFT_ID .
Now an administrator will review what you have pushed.

NOTE: DO NOT MERGE, This is for an ADMIN to PERFORM

Once the Admin verifies the Pull Request, your changes will be MERGED.


