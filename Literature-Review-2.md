# Review of Prior Work on Cloud-Based Drone Data Logging

AirData UAV

DroneDeploy

Hobbyist Koen Aerts and other contributors have created an open-source program called potdroneflightparser which implements a substantial portion of this projects goal. It takes the proprietary bin files in which the Atom (and Atom SE) stores its flight logs and converts them into human-readable data. This required substantial work on his part, to reverse-engineer the proprietary format. It implements some of the desired functionality too, such as displaying flight metrics and plotting a flight graphically on a map. potdroneflight runs on Android, iOS, MacOS, Windows and Linux (although this  requires it to be compiled manually) making it versatile for use on many different kinds of system. The program is still a work in-progress, but it is stable and open-source, meaning that it can be modified. It could make a very good starting point for the cloud backend of this project. However, further work still needs to be done to get this to function correctly as the backend.





## References

1. GitHub - koen-arts/potdroneflightparser https://github.com/koen-aerts/potdroneflightparser