# Remote Console Connection
`Revised : 25 Aug 2023`

## Overview
The headless mode provides the ability for users to connect to a simulation session remotely using any standard SSH client such as Putty (Windows), OpenSSH (Linux) or ConnectBot (Android); many others are available.

This route requires a username & password and then provides a text Console input matching that of the UI Console. See details at [[Mars Net Console]].

The headless mode creates a default `admin` user with a generated password.

This mode can support multiple concurrent sessions to the single simulation.
 
## Steps to start Headless for remote connection
There are 2 common ways to start the headless for remote connection: 

### A. Standalone
From the command line, run it as a Java application. In this mode, all log outputs will be displayed in a terminal window. 

`java -jar 3.6.0_console_java17.jar -new -timeratio 1024 -remote 18080`

Note: replace the version # with the one you're running.

### B. Docker
The mars-sim headless is also available as a Docker image. It is assumed that Docker is already installed and running. Instructions on installing docker can be found at [Get Docker](https://docs.docker.com/get-docker/)

Pre-built images can be found at [Mars Sim Docker Repo]( https://github.com/mars-sim/mars-sim/pkgs/container/mars-sim%2Fmars-sim). This page also explains how to pull the image.

Follow these standard Docker steps:

1. Pull the Docker image by selecting the desired version number. For the first time, it may take a while as no layers have been previously downloaded.
`docker pull ghcr.io/mars-sim/mars-sim/mars-sim:3.6.0`

2. Run the Docker image with mapping the outbound port number.
`docker run -d -p 18080:18080 ghcr.io/mars-sim/mars-sim/mars-sim:3.6.0`

3. Check if the container is running and find its name which is normally the last column (the container id can be used also but this is generally a hash code)
`docker container ls`

4. View output log
`docker logs <container name>`

### Confirm to Start
In both cases above the log output will contain a message confirming the start of the SSH service.

`2021-01-20T13:11:17.9 (Info) MarsProjectHeadless : Start console service on port 18080`

Also the log output of the mars-sim service will echo the generated admin password. The password is randomly generated for each new service instance; the password for any previous instance is retained and displayed instead. This is needed later and if you want to change this password.

`2021-01-20T13:11:17.9 (Info) MarsProjectHeadless : User admin has password hUCn42k`

### Steps to Connect
These steps assume that the client is running on a Windows machine with Putty installed.

1. Open the Putty client on the local desktop.

2. Create a new session to connect to _admin@localhost_ over SSH and save the new Session. Below this is called _MarsSim Local_.
image putty session. Note another host or username could be used.
<img src="https://github.com/mars-sim/mars-sim/wiki/images/putty-session.png" alt="Putty Session" width="400"/>

3. Then Open the session to the server. On the first time a confirmation is presented about the Server Host Key. This can be accepted. The host key will be stored locally so future connections will not ask.

4. You will then be prompted for the password for the 'admin' user. This is displayed in the log output as described above.

5. Enter the password from the log file. This will be prompted with the normal Console interface.
<img src="https://github.com/mars-sim/mars-sim/wiki/images/remote-console.png" alt="Remote Console" width="400"/>

6. The default admin password can be changed to a more memorable phrase if required. Run the `password` command. Note the password is echo'ed to the screen in clear text.

7. Use any normal Console command. Note there is an idle timeout of 60 minutes.

8. Disconnect at any time by executing the `exit` command. This stops the remote session but leaves the Simulation running remotely.

### Steps to Reconnect
1. Run putty on the local machine
2. Double click on the previously saved session, _MarsSim Local_ in this example.
3. The password prompt will be displayed as above.
