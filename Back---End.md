Written by: Vince Trien Ngo, and Brian Cardwell.

The main purpose of the back-end is to sniff Wifi signals of mobile devices, send that information to the database, and normalize the number of signals detected.  Normalizing is required because some users may have multiple Wifi-enabled devices and some may have no device; although the latter is less likely.  Each client has a unique ID (MAC Address) and the number of devices in the Fresno state network (Looking at their BSSID) can be associated with a particular Pi and sent to the database.  With this information, we can determine a low traffic area for studying or associate a particular area with a study group.  The technologies and libraries we will implement are below:

Operating System for Raspberry Pi 3B+ & Raspberry Pi Zero W: Kali Linux

Programming Language: Python

Libraries Using: Scapy, Aircrack-ng, Wifi

Scapy is a python library that allows for the sniffing, sending, dissecting, and forging network packets. For the purposes of this project, we will only be using the sniffing portion. The main reason for the usage of Scapy is because it is a very powerful interactive packet manipulation program.

Aircrack-ng is a suite of tools to asses WiFi network security. It has three main areas of focus, monitoring, attacking, and testing. In this case, we will be focusing on the monitoring portion.

The wifi library within python can be used to scan for networks that are available in the air. This can be used to find the Service Set Identifiers (SSID) in the area the Pi's are going to be placed in order to see how many SSIDs there are.

Clients are identifiable by monitoring the network. Each client is identifiable by its BSSID. By looking at how many stations (clients) are associated with a Fresno State Network BSSID we can see how many users are in an area.