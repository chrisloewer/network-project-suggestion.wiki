## Base Architecture

![Base architecture](http://i.imgur.com/RWqnbpQ.png)

## Layout / Wireframe

![basic wireframe](http://i.imgur.com/2MT9AXq.png)

## Design Decisions

No login
 - There is no real need for user authentication since users will have to be on the same network in order to use switches
 - Potential to limit access to webpage to those on same network as the switch  

No database
  - The switch information is simple enough to be stored as JSON
  - There are no relationships to merit a full database as a storage solution  

App sends request to arduino instead of going through server
  - Due to time restraints 
  - This forces app to be on the same network as arduino instead of having the server on the same network
  - Potential to be changed if time is available

## Timeline

![Timeline](http://i.imgur.com/VdSlohj.png)

## Class Diagram

![Class Diagram](http://i.imgur.com/x0zixA0.png)