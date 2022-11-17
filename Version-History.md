## 2.0
### Bug fixes
* `Fixed` Application no longer crashes when closing the client.
* `Fixed` Application can be opened when client is turned of and connects automatically.

### Changes
* `Added` Completely new interface and new functions.
* `Added` Now on Home Page current summoner and available chests are shown.
* `Improved` Improved stability (most time-consuming functions are running on diffrent threads).

## 1.3
### Bug fixes: 
* `Fixed` Now app doesn't need to be restarted after ARAM games.

### Changes
* `Added` Added connection button that lets you connect to the client, and react when it's closed.
* `Added` Now it is possible for application to work when the client is off.
* `Added` Introducing dark theme in All Champions View.
* `Improved` Severly increased stability. Now requests are used to communicate with the client instead of lcu_driver that caused lags.
* `Changed` New font and slightly changed design.
* `Coming Soon` Info about how many chests are available.

## 1.2
### Bug fixes: 
* `Fixed` Now it is impossible to edit information about champions in the application.

### Changes
* `Added` Simple menu is added as a sidebar.
* `Added` New funcionality. Now application also can check available champions in ARAM lobby and give information about them. (It may be neccessairy to restart app if a new ARAM game is started.)

## 1.1
### Bug fixes: 
* `Fixed` App used to show champions with mastery points higher than zero. Now it shows the champions player owns as intended. 

### Changes
* At the moment it is only possible to check chests for a player that is currently logged in the League Client.

## 1.0
First version of the app.
* App provides a simple interface in order to check champions with available chests.