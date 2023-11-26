### In order to do this, you must have completed all of the setup prerequisites, Windows program installations and setup, and cloned the repo to your machine. If you haven't done those steps, please return to those documents.

This setup is essentially a "two step" process that you'll do each time you need to test locally. 

First you build the environment to set up the "server" on your machine. This will allow you to run the game in a browser on your computer and make changes to the game without affecting production.

Then, you will start a session which will URL for you to access the LooperLands game locally on your computer.

***


## Build a Local LooperLands Environment 

* First, make sure you're working in the test branch you created earlier. Near the bottom-left corner, click the "branch" icon next to the blue "WSL: Ubuntu" button, it may say "Main" to start, until you change it to the branch you created.

* Next run the following command to install `jq`
```bash
sudo apt-get install jq
```

* Now, in the Ubuntu terminal within VS Code, type the following command. Make sure to replace the `<api-key-here>` portion with the key provided to you by the LooperLands team. _Please Note: This entire command goes on one line._
> LOOPWORMS_API_KEY=`<api-key-here>`
LOOPWORMS_LOOPERLANDS_BASE_URL=https://loopworms.io/DEV/LooperLands ./run-local.sh

* After entering the command, if it was typed correctly, it should begin building the environment and installing all of the necessary dependencies. This part may take around 10 minutes or so, depending on the speed of your computer. Subsequent builds will happen much faster.
     * A lot of blue text should be scrolling across your screen. 

* Upon completion, you may see a "Windows Security Alert" pop up for Docker Desktop, select "Allow access" to continue.

* After accepting the alert and returning to VS Code, within the terminal, you should see a few worlds get created and some other details regarding your local server that you just setup such as the local IP address of 127.0.0.1 and that it's listening on port 8000.


## Start a Session

* Next, to start a session, you need to create a second terminal session by clicking the "Terminal" menu at the top of VS Code and then select "New Terminal".

* The window should look the same, however, on the right-side of the screen next to the terminal window, you can see where it has created two terminal sessions (called bash). You can click between them to go between the two sessions.

* In the new terminal window, type the following command replacing the "<api-key-here>" portion with the api key provided to you by the LooperLands team. Additionally, you must replace all information listed in brackets below. Local environment does not provide a connection/avatar selection screen so you must manually enter the information below with your walletID, the nftID, and mapID you wish to connect to upon loading into the game. Make sure to remove all brackets and include a space between each input. This command including your appended inputs should all be ONE line / command!

> LOOPWORMS_API_KEY=<api-key-here> ./local-session.sh <walletID> <nftID> <mapID> <checkpointID> <xp>

Example: 
> LOOPWORMS_API_KEY=267example9 ./local-session.sh 0xC0123abc123abc123abc123abc123abc123abc12 0xd123abc123abc123abc123abc123abc123abc123abc123abc123abc123abc123 main 1 1000000

(Replace main with you mapId / name if you want to load into your newly made map)

_Note: This command will initiate a new session and allow you to connect to the environment locally within your browser. Keep an eye out for any errors here. You can ignore the "open: command not found" as Windows does not like the "open" command used by Linux. Any other errors should be reported as the session may not work properly._

* Going back into the other terminal (bash) session that you created the build in, you can now see that there is a "New Session" listed under the build.

* Go back into the other terminal (bash) session you were in and copy, or click, the URL that it printed out and paste it into a browser on Windows to test.

* If everything works correctly, it should begin loading the "LooperLands" world that you just setup.

***

You have now completed all of the setup needed to run a local instance of LooperLands on your computer to use for testing purposes. Changes can be pushed to production but that will be covered in another document. 

### Initial setup is now complete and you're ready to begin testing sprites, maps, and anything else.