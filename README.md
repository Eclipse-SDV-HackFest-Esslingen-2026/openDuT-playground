# openDuT

You can find information about openDuT on our webpage at: [https://opendut.eclipse.dev/](https://opendut.eclipse.dev/)
To learn how to use openDuT, see the chapter "User Manual" in the Documentation.  
If you'd like to learn more on how it works behind the scenes, you can check out the chapter "Architecture".

For the Hackfest, we have prepared Raspberry Pis with the openDuT edge software installed, as well as an openDuT backend. Come to the openDuT table if you need access.  

We have prepared some challenges, to give you an idea what can be done with openDuT.  
The challenges do not have to be tackled in order and if you have other ideas, do let us know and we'll see, how we can best realize your ideas.


## Challenge 1: Remote ECU Connection

The goal is to allow the other teams to test against the cars without having to go outside.

![](assets/overview-challenge-a.png)

The Classic Diagnostic Adapter (CDA) coaches are already briefed on how openDuT works, so we'll start with them.


#### Bonus Goal
OpenDuT allows dynamically changing connections, so we can have just one Pi inside, which can connect to different cars as we need it.  
Use openDuT's web-UI or the openDuT CLI (CLEO) to try this out.


## Challenge 2: Virtual CDA over openDuT

This needs at least 2 PCs/students and some experience with Docker Compose is also helpful.

The goal is to take CDA's virtual simulation and split it in half.  
Then run one half on one PC, the other half on another PC, and connect them via openDuT like so:

![](assets/overview-challenge-b.png)

CDA's virtual simulation can be found here: [https://github.com/eclipse-opensovd/classic-diagnostic-adapter/blob/main/testcontainer/docker-compose.yml](https://github.com/eclipse-opensovd/classic-diagnostic-adapter/blob/main/testcontainer/docker-compose.yml)

A fully virtualized setup has the advantage that it can be run in CI/CD. Alternatively, one half of the setup could be run virtually, with the other half in hardware, to allow testing both hardware and virtual ECUs together.


#### Goal 1
Establish the connection via Raspberry Pis that are connected to your PCs.

#### Goal 2
Run the EDGARs in Docker containers on your PCs, without using Raspberry Pis.  
Make sure to connect your PCs to the WiFi router that we provide, as the guest WiFi likely does not allow direct connections between PCs.

Bonus: OpenDuT should be able to work without direct connections, too, if necessary.  
To try this out, put one of the PCs into a different WiFi (with internet access).


## Challenge 3: Set up openDuT Edge Devices

If you're interested in how to set up a Raspberry Pi with the openDuT edge software (or in case we just need additional Raspberry Pis for testing), we've brought additional hardware that we can set up.

The rough steps are:

1. Flash an SD-card via Raspberry Pi Imager.
2. Put the SD-card into the Raspberry Pi.
3. Connect the Raspberry Pi to a screen, keyboard and power.
4. Create the peer in the openDuT Backend.
5. Follow the steps in the documentation under User Manual → EDGAR → Setup.
