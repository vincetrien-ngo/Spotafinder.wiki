Vince - Brian

Operating System for Raspberry Pi 3B+ & Raspberry Pi Zero W: Kali Linux

Programming Language: Python

Libraries Using: Scapy, Aircrack-ng, Wifi

Scapy is a python library that allows for the sniffing, sending, dissecting, and forging network packets. For the purposes of this project, we will only be using the sniffing portion. The main reason for the usage of Scapy is because it is a very powerful interactive packet manipulation program.

Aircrack-ng is a suite of tools to asses WiFi network security. It has three main areas of focus, monitoring, attacking, and testing. In this case, we will be focusing on the monitoring portion.

The wifi library within python can be used to scan for networks that are available in the air. This can be used to find the Service Set Identifiers(SSID) in the area the Pi's are going to be placed in order to see how many SSIDs there are.

Clients are identifiable by monitoring the network. Each client is identifiable by its BSSID. By counting the BSSID's we will be able to see how many clients there are on the network.