## Prerequirements

To use the project you need to install several things :
* Install the latest version of [Max](https://cycling74.com/downloads).
* Install [python](https://www.python.org) 3.x (tested with python3.7, 3.8, 3.10, 3.11).
* Install [spat5 package](https://forum.ircam.fr/projects/detail/spat/) for Max. If you do face issues when installing spat, please refer to [this guide](https://discussion.forum.ircam.fr/t/spat-5-for-max-read-this-first/21628).


## Installation

Download the latest release: [https://github.com/leohuet/MEN_GMU-Strategy/releases](https://github.com/leohuet/MEN_GMU-Strategy/releases)


## Opening the project

Once the project downloaded, unzip it. Then, open the Max project by double clicking on ``./Musique-echelle-nano/Musique-echelle-nano.maxproj``. Once opened, the window should look like this : 

<img width="1512" alt="opening_window" src="https://github.com/leohuet/MechaCellSounds/blob/main/Musique-echelle-nano/media/pics/wiki/opening_window.png">


Here, you can select the number of users needed (you can go up to 10 but I recommend max 5 users).


## Demo project

To simply use the data provided with the project, just launch the web interface, chose your audio output device, turn audio on, and you're good to go.


## Setting up

You now have access to the main control panel. It contains several steps : 
* The first step is to generate the data and the heat maps from your xlsx data files. To that aim, check the "Step 1 : Data processing" panel. You will have to install the python dependencies. Then, drag and drop the folder containing the data files to the required zone. Finally, click on "Process files". More details in the [[Generate new data]] page.
* Once this done, you can launch the web interface used to interact with the system. More details in [[The web interface]] page.
* Finally, check your audio settings in the specific panel, with care to the output device. Don't forget to start the audio. More details in the [[Audio settings]] page.