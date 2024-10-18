# Review of Prior Work on Cloud-Based Drone Data Logging

### Airdata UAV

There are a handful of commercial programs that provide cloud-based storage and viewing for flight logs. The leading program in this space is called Airdata UAV. It has implemented some very advanced features such as wind and weather data and management features for operating a large fleet of drones, making it suitable for enterprise use. It supports an impressive array of drones, but only a small handful of ultralight hobbyist drones, mostly ones manufactured by DJI [1]. It is a proprietary system and utilizes a freemium business model. However, the free version provides only basic logging for a limited number of flights, is supported by ads, and can take a while to process data because it de-prioritizes processing for free users [2]. More importantly, video storage and playback is not supported for any tier of the program [3]. Overall, while the proprietary nature prevents us from applying any of the work done here to an open-source program deployed on public cloud infrastructure, it is an impressive proof-of-concept that we can take inspiration from.

### DroneDeploy

Another commercial program providing cloud-based flight logging is DroneDeploy. However, it only includes this service as part of its greater function of assembling maps from photos taken by drone. It is really more of an enterprise product for mapping geographic sites using drone photography. As such, it is expensive to the point of being prohibitive for hobbyist users [4]. While it supports some ultralight hobbyist drones, its recommended use is with larger, more expensive enterprise-grade drones [5]. However, unlike Airdata, it can store flight video in the cloud and even play it back alongside the flight log's map [6] which was one of the stretch goals of this project. While DroneDeploy implements most of what this project seeks to accomplish, it is a complex and expensive enterprise product unsuited to hobbyist pilots.

### potdroneflightparser

Hobbyist Koen Aerts and other contributors have created an open-source program called potdroneflightparser which implements a substantial portion of this projects goal. It takes the proprietary bin files in which the Atom (and Atom SE) stores its flight logs and converts them into human-readable data. This required substantial work on his part, to reverse-engineer the proprietary format. It implements some of the desired functionality too, such as displaying flight metrics and plotting a flight graphically on a map. potdroneflight runs on Android, iOS, MacOS, Windows and Linux (although this  requires it to be compiled manually) making it versatile for use on many different kinds of system [7]. The program is still a work in-progress, but it is stable and open-source, meaning that it can be modified. It could make a very good starting point for the cloud backend of this project. However, further work still needs to be done to get this to function correctly as the back-end.

## References

1. AirData UAV - Supported Aircraft - https://airdata.com/features#tab-panel-2

2. AirDate UAV - Pricing - https://airdata.com/pricing

3. AirData UAV - Video cache has stopped because... - https://app.airdata.com/wiki/Notifications/Video+cache+has+stopped+because+there+is+not+enough+storage+space.+You+can+enable+Auto+Cache+Clear+or+manually+delete+cache+to+get+enough+space

4. DroneDeploy - Pricing Plans - https://dronedeploy.com/pricing

5. DroneDeploy - Recommended and Supported Drones - https://help.dronedeploy.com/hc/en-us/articles/1500004964842-Recommended-and-Supported-Drones

6. DroneDeploy - Planning a Video Flight - https://help.dronedeploy.com/hc/en-us/articles/1500004964202-Planning-a-Video-Flight

7. GitHub - koen-arts/potdroneflightparser https://github.com/koen-aerts/potdroneflightparser