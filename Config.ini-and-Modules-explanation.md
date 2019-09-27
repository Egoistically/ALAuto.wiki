## Config
Now modules without additional settings are all grouped under the Modules tab. All of them come disabled by default, if you want to enable any change it to `True`.

### [Network]
**Service:** IP and port adb will try to connect to.  
Example: `127.0.0.1:62025`.

### [Combat]
**Map:** Map to automate combat on. It does not support hard mode nor events for now. Only supports from world 1 to 8.  
Default: `3-4`.  
**RetireCycle:** Number of combats in-between each retirement (and enhancement for now) cycle.  
Default: `2`.  

### [Modules]
**Commissions:**
Checks if there are any urgent commissions, if there are none it will scroll down and tap the last daily one.  
It does not check for requirements being met or not, be aware.  
**Enhancement:**
Automatically enhances the first ship on your favorites list.  
**Missions:**
Collects completed missions.   
**Retirement:**
Only retires commons and rares, it uses in-game sorting filters so you shouldn't worry about it going insane.  

### [Events]
**Event:** Name of the event to automate (only `Crosswave` is supported for now).  
Default: `Crosswave`.  
**Levels:** List of levels you want to automate in the event. H is hard, N is normal and E is easy.    
Default: `EX,H,N,E`.
