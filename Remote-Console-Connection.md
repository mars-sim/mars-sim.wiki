# Remote Console Connection
`Revised : 20 Jan 2021`

## Overview
The headless mode provides the ability for users to connect remote using any standard SSH client. 

Examples are Putty (Windows), OpenSSH (Linux) or ConnectBot (Android); many others are available.

This route requires a username & password and then provides a text Console input matching that of the UI Console. Details [[Mars Net Console]].

The headless mode creates a default 'admin' user with a generated password.

This mode can support multiple concurrent session to the single simulation.
 
## Steps to Connect
These steps assume that the client is running on a Windows machine with Putty installed.

1. Run the mars-sim in headless mode. This will open a SSH service on port 18080 by default.

`java -jar mars-sim-headless-3.1.2-jar-with-dependencies.jar -new -timeratio 1024 -remote 18080`

2. The simulation will start and open a SSH service as shown in the log output.

`2021-01-20T13:11:17.9 (Info) MarsProjectHeadless : Start console service on port 18080`

3. Open the Putty client on the local desktop.

4. Create a new session to connect to _admin@localhost_ over SSH and save the new Session. Below this is called _MarsSim Local_.
image putty session. Note another host or username could be used.
<img src="https://github.com/mars-sim/mars-sim/wiki/images/putty-session.png" alt="Putty Session" width="400"/>

5. Then Open the session to the server. On the first time a confirmation is presented about the Server Host Key. This can be accepted. The host key will be stored locally so future connections will not ask.

6. You will then be prompted for the password for the 'admin' user. Look at the log output of the mars-sim service where the generated password is displayed. The password is randomly generated for each new service instance.

`2021-01-20T13:11:17.9 (Info) MarsProjectHeadless : User admin has password hUCn42k`

7. Enter the password from the log file. This will be prompted with the normal Console interface.
<img src="https://github.com/mars-sim/mars-sim/wiki/images/remote-console.png" alt="Remote Console" width="400"/>

8. The default admin password can be changed to a more memorable phrase if required. Run the `password` command. Note the password is echo'ed to the screen in clear text.

9. You can use any normal Console command. Note there is an idle timeout of 60 minutes.

10. Disconnect at any time by executing the `exit` command. This stops the remote session but leaves the Simulation running remotely.

## Step to Reconnect
To reconnect:
1. Run putty on the local machine
2. Double click on the previously saved session, _MarsSim Local_ in this example.
3. The password prompt will be displayed as above.
