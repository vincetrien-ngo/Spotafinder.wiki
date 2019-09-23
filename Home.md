Welcome to the Spotafinder wiki!


# Spotafinder

Group Project for CSCI 150, Dr. Alex Liu @ California State University, Fresno

Team members: Vince Trien Ngo, Khai Pham, Brian Cardwell, David Rodriguez, Israel

# Background

The purpose of the project is to solve the problem of students searching endlessly for a quiet space to study on campus.  It also gives students a resource to find study groups if they prefer to group study.

This issue can be solved by developing a mobile app that will give a real-time report of congestion levels in a particular study room/library section. This is accomplished by using Raspberry Pi's to sniff for Wifi signals within a defined radius and use that information to approximate the number of people in the radius. This data will then be sent to a firebase database to update the real-time data and a react native mobile front-end display the information to the user.