**Problem Statement**

While currently available models of handheld GPS navigators are convenient, reliable, and energy-efficient, they all suffer from two majors limitations in my opinion. The first is that they often do not support every global-level satellite constellation (GPS, GLONASS, GALILEO, and BeiDou). Because of this, Even the best rated consumer model (Garmin GPSMAP 67i) lacks support for the GLONASS and BeiDou constellations. As each navigation satellite belongs to a specific constellation, this somewhat limits the device's capability. The second issue is that as entirely proprietary products, they lack software customization and rely on proprietary software and subscription fees for navigation functionality.

**Proposed Solution**

Obviously, handheld GPS devices rely on proprietary technology with no open source alternative. However, I want to design a device of this sort using commercial off-the-shelf (COTS) components and free, opens-source software (FOSS) wherever possible. As for hardware, a single-board computer such as a raspberry pi, with off-the-shelf GPS module(s) and 3D-printed housing suits this purpose. The physical design will put an emphasis on reliability and efficiency, to last for several days without charging and withstand harsh outdoor conditions. For software, I would like to implement navigation using open-source maps. If possible, I would also like to implement other common handheld GPS features such as weather information from NOAA satellites.

**Scope**

* Assembled with commercial off-the-shelf (COTS) components

* Rugged physical design

* Enough battery / low enough power consumption to last several days

* Linux-based system using mostly open-source software
 
* Implementation of navigation using open-source maps

* Other features worth exploring if time allows: weather data from MOAA, satellite communication, 

**References**
