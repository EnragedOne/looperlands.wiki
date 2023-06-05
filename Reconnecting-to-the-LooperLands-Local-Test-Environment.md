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

* In the new terminal window, type the following command replacing the "<api-key-here>" portion with the api key provided to you by the LooperLands team and then press enter.
> LOOPWORMS_API_KEY=<api-key-here> ./local-session.sh

* Copy, or click, the URL that it printed out and paste it into a browser on Windows to test.