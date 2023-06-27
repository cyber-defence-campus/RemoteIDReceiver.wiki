# Running drone monitoring application

**_IMPORTANT:_** due to relative paths, within the application, the 
application has to be started while in this directory 
`/Receiver/`.

The application can be manually started by using a shell script `run-demo.sh`. 
The script uses the Pipfile.lock to create a virtual environment, install 
all required dependencies and then start the application. The application 
can be started in two different modes:
 - pcap file-mode and
 - interface-mode

which will be explained in detail below.

The frontend of the application will run on [localhost:8080](127.0.0.1:8080).
A documentation of the API can be found on 
[localhost:8080/docs](127.0.0.1:8080/docs) while the application is running.

### Pcap file-mode

Run terminal command:
```bash
./backend/dronesniffer/run-demo.sh
```

The pcap file-mode requires a pre-captured pcap-file. The subdirectory 
`./backend/dronesniffer/resources` contains example pcap-files, which can be 
used. Per default the pcap file `alessa_beacon.pcapng` is used. Currently, 
other files can only be selected if the corresponding code section is adjusted.

To use another file, change the value of the`file`-variable (on row 58) in the 
file `/backend/dronesniffer/drone_sniffer.py` to the desired file path. and 
restart the application with the above-mentioned command. 

### Interface-mode

Run terminal command:
```bash
./backend/dronesniffer/run-demo.sh -i <interface-name>
```

With the `-i`-flag the application will sniff in real-time on the selected 
interface. If no value is passed down for the `<interface-name>` a default 
interface _wlx801f02f1e3c9_ will be used. Currently, this can not be 
overwritten.
 
The interface will be set to monitor mode, which requires root privileges.