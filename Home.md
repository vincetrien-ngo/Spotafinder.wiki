Welcome to the Spotafinder wiki!


# Spotafinder

Group Project for CSCI 150, Dr. Alex Liu @ California State University, Fresno

Team members: Vince Trien Ngo, Khai Pham, Brian Cardwell, David Rodriguez, Israel

# Background

The purpose of the project is to solve the problem of students searching endlessly for a quiet space to study on campus.  It also gives students a resource to find study groups if they prefer to group study.

This issue can be solved by developing a mobile app that will give a real-time report of congestion levels in a particular study room/library section. This is accomplished by using Raspberry Pi's to sniff for Wifi signals within a defined radius and use that information to approximate the number of people in the radius. This data will then be sent to a firebase database to update the real-time data and a react native mobile front-end display the information to the user.

The Functional Requirements are as follows:

**ID: FR1**
TITLE: Download Mobile App

DESC: Users will download the free Mobile App through an App Store.

RAT: In order for a user to download the mobile application. 
DEP: None

**ID: FR2**
TITLE: Download New Releases
DESC: Users need to have download access to new releases of the App.
RAT: In order for a user to update the mobile application. 
DEP: FR1

**ID: FR3**
TITLE: User Registration
DESC: The user will be require to sign up for a user account to access application features.  The user has the option of using Google Authentication or providing a username, password, and email address.
RAT: In order to register the user account.
DEP: FR1

**ID: FR4**
TITLE: User Log-in
DESC: The user will be required to log-in to their account if they have logged out.  Once the user has logged in, the application will automatically keep the user logged in when launching the App in the future.
RAT: In order for a user to log-in to their account.
DEP: FR3

**ID: FR5**
TITLE: Reset Password
DESC: A registered user who forgot their password can request an email to reset their password.
RAT: For a user to reset their password.
DEP: FR3

**ID: FR6**
TITLE: Congestion Level Diagram
DESC: A diagram showing the congestion level of a particular area will be displayed in real-time. 
RAT: To show the user which areas are congested.
DEP: FR3

**ID: FR7**
TITLE: Create Study Group
DESC: A user can create a study group if they are in a certain area and want other user to join them in studying a particular subject.
RAT: For a user to find other users who want to group study.
DEP: FR3

**ID: FR8**
TITLE: Find Study Group
DESC: A user can search for a study group of a particular subject.  If any active groups are created it will show their location.
RAT: For a user to find other users who want to group study.
DEP: FR3

**ID: FR9**
TITLE: Database
DESC: A Firebase Database to update congestion levels and group study areas in real-time.
RAT: To store data of user congestion and study groups.
DEP: FR13

**ID: FR10**
TITLE: Detect Wifi Signal 
DESC: Wifi card with monitor mode will detect wifi signals and program will read from the Wifi card.
RAT: To determine number devices in an certain area.
DEP: None

**ID: FR11**
TITLE: Differentiate Devices
DESC: Determine the MAC address of each device to count the number of users.
RAT: To determine number devices in an certain area.
DEP: FR10

**ID: FR12**
TITLE: Normalize Number of Devices
DESC: Use normalizing algorithm to account for users who may have more or less than one device.
RAT: To determine number devices in an certain area.
DEP: FR11

**ID: FR13**
TITLE: Send Data to Database
DESC: Send the normalized congestion count to the database to update mobile app.
RAT: To update the congestion of a certain area.
DEP: FR12