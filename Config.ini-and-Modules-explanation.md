## Config
Each module has an Enabled setting, I won't bother mentioning these since they're self-explanatory.

### [Network]
**Service:** IP and port ADB will try to connect to.  
Example: `127.0.0.1:62025`.

### [Combat]
**Map:** Map to automate combat on. It does not support hard mode nor events for now. Only supports from world 1 to 8.  
Default: `3-4`.  
**RetireCycle:** Number of combats in-between each retirement (and enhancement for now) cycle.  
Default: `2`.  

## Modules

### Commissions
Checks if there are any urgent commissions, if there are none it will scroll down and tap the last daily one. It does not check for requirements being met or not, be aware.  

### Enhancement
Automatically enhances the first ship on your favorites list.  

### Missions
Collects completed missions.  

### Retirement
Only retires commons and rares, it uses in-game sorting filters so you shouldn't worry about it going insane.