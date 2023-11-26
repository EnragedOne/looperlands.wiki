### Reconnecting to the environment is simple. 

* Ensure that Docker Desktop has been started and is running. 
* Start VS Code.
     * It should automatically reconnect to the WSL/Ubuntu "Remote Session". You should see "LOOPERLANDS [WSL:UBUNTU]" in the Explorer. In the lower-left corner, it should say "Opening Remote..." and you should see some messages in the lower-right corner showing it is starting WSL.
* If VS Code does not automatically reconnect, select the “looperlands [WSL: Ubuntu]” link under “Recent”  near the bottom and it will connect to the environment.
* If neither of these options work, try manually reconnecting (Link not setup yet).

* In the Ubuntu terminal within VS Code, type the following command. Make sure to replace the "<api-key-here>" portion with the key provided to you by the LooperLands team. _Please Note: This entire command goes on one line._
> LOOPWORMS_API_KEY=<api-key-here>
LOOPWORMS_LOOPERLANDS_BASE_URL=htps://loopworms.io/DEV/LooperLands ./run-local.sh 

* Upon completion, you should see some worlds get created and the other details regarding your local server.

* Next, create a second terminal session by clicking the "Terminal" menu at the top of VS Code and then select "New Terminal".

* In the new terminal window, type the following command replacing the "<api-key-here>" portion with the api key provided to you by the LooperLands team. Additionally, you must replace all information listed in brackets below. Local environment does not provide a connection/avatar selection screen so you must manually enter the information below with your walletID, the nftID, and mapID you wish to connect to upon loading into the game. Make sure to remove all brackets and include a space between each input. This command including your appended inputs should all be ONE line / command!

> LOOPWORMS_API_KEY=<api-key-here> ./local-session.sh <walletID> <nftID> <mapID> <checkpointID> <xp>

Example: 
> LOOPWORMS_API_KEY=267example9 ./local-session.sh 0xC0123abc123abc123abc123abc123abc123abc12 0xd123abc123abc123abc123abc123abc123abc123abc123abc123abc123abc123 main 1 1000000

(Replace main with you mapId / name if you want to load into your newly made map)

* Copy, or click, the URL that it printed out and paste it into a browser on Windows to test.