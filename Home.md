# C5551 Advance Software Engineering Lab Assignment 5
## Advanced Ionic Programming using Native plugin and Firebase as a service
By NagaBabu Chilkuri(class id = 4) and Bharani Yellanki(class id = 27)

Table of Contents:

* Introduction
* Pages
* Plugin-Geolocation
* Firebase service

### Introduction
The aim is to create an Ionic app with a native plugin(Geolocation) using Firebase authentication and to store the data from the plugin into Firebase Database.

### Pages
The app consists of the following pages:
* Sign up Page:
A user can sign up through this page, using email id and a password. The method used for creating and loggin in is Email/Password authentication provided by Firebase.

![](https://github.com/Nagu34/IonicApp/blob/master/src/Screenshots/Screen%20Shot%202019-09-22%20at%205.38.57%20AM.png) 

* Sign In page:
Google Firebase stores the users info and one can log in after signing up. 

![](https://github.com/Nagu34/IonicApp/blob/master/src/Screenshots/Screen%20Shot%202019-09-22%20at%205.40.46%20AM.png)

![](https://github.com/Nagu34/IonicApp/blob/master/src/Screenshots/Screen%20Shot%202019-09-22%20at%205.39.40%20AM.png)

* Plugin Page:
Ionic's native plugin Geolocation has been implemented to get the current location's latitude, longitude, altitute, accuracy and altitude accuracy. 

### Plugin-Geolocation
Upon clicking on the Get Position button, a popup comes up which asks for the permission to use the current location. Based on that location, the plugin returns the coordinates of the current location which is displayed on the screen.

![](https://github.com/Nagu34/IonicApp/blob/master/src/Screenshots/Screen%20Shot%202019-09-22%20at%208.53.39%20PM.png)

### Firebase service
This data retrieved is pushed on the Firebase Database and also retrieved back and displayed on the screen when the user returns for the second time.
 
![](https://github.com/Nagu34/IonicApp/blob/master/src/Screenshots/Screen%20Shot%202019-09-22%20at%208.48.46%20PM.png)

 

