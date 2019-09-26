Written by: Israel Perez
# Firebase

### Why firebase?
**Real-Time**

It provides real-time data to the user. Users do not need to refresh device to get the most up to date information. Data communication between device and database is quick and easy. Most importantly nothing can be lost even if it goes offline, data will stay available to the users.

**Authentication**

It also provides authentication. Users will be able to create passwords, use phone numbers, or use federated identity providers.
* Federated Identity Providers: Google, Facebook, Twitter, GitHub.

Firebase authentication also takes care of security aspect with regards to authentication like account recovery.

As for our project we will allow users to create an account using an email and password, google account, and lastly a guest account for any visitors that may come onto campus to looking for an open area.

### How will this connect with front end?
We will create an active firebase project and connect it via Android and iOS in order to use it with both mobile applications. 
### How will this connect with hardware (Raspberry Pi)?
In order for the user to know of the most up to date information we will need to communicate data from the Pi to the firebase. The firebase will then work with the front end to output data in a simpler form for the user to read.

To setup the communication line between the Pi and database we will be using a python library. It will take the signals that the Pi picks up and process that data on the device before sending it out to the database.