# Review of Prior Work on Cloud-Based Drone Data Logging

### Airdata UAV

There are a handful of commercial programs that provide cloud-based storage and viewing for flight logs. The leading program in this space is called Airdata UAV. It has implemented some very advanced features such as wind and weather data and management features for operating a large fleet of drones, making it suitable for enterprise use. It is a proprietary system and utilizes a freemium business model. However, the free version provides only basic logging for a limited number of flights, is supported by ads, and can take a while to process data because it de-prioritizes processing for free users [1]. More importantly, video storage and playback is not supported for any tier of the program [2].

### DroneDeploy

### potdroneflightparser

Hobbyist Koen Aerts and other contributors have created an open-source program called potdroneflightparser which implements a substantial portion of this projects goal. It takes the proprietary bin files in which the Atom (and Atom SE) stores its flight logs and converts them into human-readable data. This required substantial work on his part, to reverse-engineer the proprietary format. It implements some of the desired functionality too, such as displaying flight metrics and plotting a flight graphically on a map. potdroneflight runs on Android, iOS, MacOS, Windows and Linux (although this  requires it to be compiled manually) making it versatile for use on many different kinds of system. The program is still a work in-progress, but it is stable and open-source, meaning that it can be modified. It could make a very good starting point for the cloud backend of this project. However, further work still needs to be done to get this to function correctly as the backend.





## References

1. https://airdata.com/pricing

2. https://app.airdata.com/wiki/Notifications/Video+cache+has+stopped+because+there+is+not+enough+storage+space.+You+can+enable+Auto+Cache+Clear+or+manually+delete+cache+to+get+enough+space

. GitHub - koen-arts/potdroneflightparser https://github.com/koen-aerts/potdroneflightparser