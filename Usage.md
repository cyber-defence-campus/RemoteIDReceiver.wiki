# Usage

1. Access web application from web browser: `<web_app_host_ip>.local` (in this case, the Raspberry´s IP address)

Whenever a browser accesses the application for the first time (e.g., from a tablet or a laptop), a setup 
view appears (see below), requesting a google maps key.

![Setup view](https://github.com/cyber-defence-campus/RemoteIDReceiver/blob/main/Receiver/resources/images/setupview.png)

2. Choose monitoring WLAN interface.
After the google maps key is accepted a map appears with multiple controls. The 
picture below displays this view (monitor view). To start monitoring, 
an WLAN interface (**with monitor mode capabilities**) has to be chosen via the Settings (in the top left corner) 
and saved. Since it is a google maps beneath, two map options (Regular and 
Satellite) above the Settings are available.

![Spoofed drone](https://github.com/cyber-defence-campus/RemoteIDReceiver/blob/main/Receiver/resources/images/monitorview.png)

3. View drones

Actively monitored drones are listed in the list in the bottom left corner. 
Optionally the flown path of the drone as well as the pilot location 
("P"-pin) and the starting point (home location, "H"-pin). Each drone 
receives its own colour to distinguish the different drones. To display drone details, 
simply click on the drone.

An already completed flight of a drone can be replayed by the "play"-button 
displayed in the metrics data of the drone. This can be opened by either 
clicking on a drone or via the "Active Drones" list and clicking the 
metrics-emoji.

![Replay View](https://github.com/cyber-defence-campus/RemoteIDReceiver/blob/main/Receiver/resources/images/replayview.png)

The application has also a built-in spoofing detection mechanism, which 
checks the distance from the pilot to the drone. If it is above 15 km, the 
drone will be marked with an exclamation mark, which can be seen in the 
picture below.

![Spoofed drone](https://github.com/cyber-defence-campus/RemoteIDReceiver/blob/main/Receiver/resources/images/spoofingdetection.png)

For further instructions please read Section 5.2.2 of [the Bachelor thesis](Bachelor_Thesis_Drone_Monitoring_System.pdf).