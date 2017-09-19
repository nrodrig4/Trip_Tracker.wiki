Welcome to the Trip_Tracker wiki!
This document is just a summary of the application and it's processes.

SplashActivity.java is the first activity that opens the app. Followed by the UserLogin.java

UserLogin.java is where the user can either create a new profile or choose from an existing travel profile to record his/her trips. 

The user is then taken to Main2Activity.java. This class is essentially wraps around MainActivity.java, it contains the navigational menus and headers. MainActivity.java contains the main view of the application which contains the user's speed and gps information, a map to show precisely where they are in the world and a realtime graph that displays the user speed and average speed history. The is also where the user can record his/her trip. 

The navigation bar on the left of the application contains buttons that take the user to the Trip History, User Statistics, Offline Map Downloads, and Settings activities. 

The Trip History Activity displays every trip that the user has recorded along with their corresponding routes and stats on a map.

The User Statistics window displays the users day-to-day stats or their all-time driving stats depending on what they want to see.

The Offline Map Downloads window is simply an activity that lets the user download different sections of the map to use offline.

The settings activity is where the user can go to change to various color schemes and control his/her personal settings. 

The MapBox Map API is used for all of the map and user tracking aspects of the app.   