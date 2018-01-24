Welcome to the simple-ChatBot wiki!


## Installation

Clone(download) the repository from GitHub to the IxE. 

1. Go to the home folder ```shell cd ~ ```
1. Clone the git repository ```shell git clone https://github.com/FAR-Lab/simple-ChatBot simple-ChatBot```
1. We change directory into the downloaded folder with ```shell cd simple-ChatBot```
1. Let npm install the required node packages with ```shell npm install```

At this point, you will have downloaded the main program and all required packages to run it. 

## Start-Up
Now we need to start the server and connect to it with a browser.
We start the server by typing ```shell node chatServer.js```

In a browser go to ```shell ixe[00].local:8001``` (replace the [00] with the number associated with that interaction engine).

Once loaded, you should see a text field and the first greeting from the ChatBot.

If that did not happen there are a few things you can easily check/debug:
1. verify that the server is running. The command line window should say 
   ```shell pi@ixe[00]:~/simple-ChatBot $node chatServer.js 
   listening on *:8001
   a new user connected
   ``` if that is not the case, verify that you are in the right folder and have done all the necessary steps to installing the additional packages. One way to very fy that is by typing ```pwd``` to see if you really are working in the correct directory. The answer that pops-up should be something like ```shell /home/pi/simple-ChatBot $```.  Very fy that you have all files in the folder with ```shell ls ```. The item list should be
```shell pi@ixe[00]:~/test/simple-ChatBot $ ls
chatServer.js  license.txt  node_modules  package.json  package-lock.json  public  README.txt
```

1. Make sure that you are connected to the same network as the interaction engine. This type of server is typically only routed/addressable locally i.e. when you are on the same network.
1.



