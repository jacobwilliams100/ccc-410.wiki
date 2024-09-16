**Problem Statement**

While currently available models of handheld GPS navigators are convenient, reliable, and energy-efficient, they all suffer from two majors limitations in my opinion. The first is that they often do not support every global-level satellite constellation (GPS, GLONASS, Galileo, and BeiDou). Because of this, Even the best rated consumer model (Garmin GPSMAP 67i) lacks support for the GLONASS and BeiDou constellations. As each navigation satellite belongs to a specific constellation, this somewhat limits the device's capability. The second issue is that as entirely proprietary products, they lack software customization and rely on proprietary software and subscription fees for navigation functionality.

**Proposed Solution**

Obviously, handheld GPS devices rely on proprietary technology with no open source alternative. However, I want to design a device of this sort using commercial off-the-shelf (COTS) components and free, opens-source software (FOSS) wherever possible. As for hardware, a single-board computer such as a raspberry pi, with off-the-shelf GPS module(s) and 3D-printed housing suits this purpose. The physical design will put an emphasis on reliability and efficiency, to last for several days without charging and withstand harsh outdoor conditions. For software, I would like to implement a navigation GUI using open-source maps. If possible, I would also like to implement other common handheld GPS features such as weather information from NOAA satellites.

**Scope**

* Assembled with commercial off-the-shelf (COTS) components

* Rugged physical design

* Enough battery / low enough power consumption to last several days

* Linux-based system using mostly open-source software
 
* Implementation of navigation using open-source maps

* Other features worth exploring if time allows: weather data from MOAA, satellite communication

**References**

Global GPS Systems - GNSS Constellations: How They Work and How They Improve GPS
https://globalgpssystems.com/gnss/gnss-constellations-how-they-work-and-how-they-improve-gps/

Wikipedia.org - Comparison of Free Off-line Satellite Navigation Software
https://en.wikipedia.org/wiki/Comparison_of_free_off-line_satellite_navigation_software

Switchback Travel - Best Handheld GPS of 2024
https://www.switchbacktravel.com/best-handheld-gps

Jason Antman's Blog - DIY Raspberry Pi Zero GPS Track Logger 
https://blog.jasonantman.com/2018/03/diy-raspberry-pi-zero-gps-track-logger/

Hadi Karimi - An Analysis of Satellite Visibility and Single Point Positioning with GPS, GLONASS, Galileo, and BeiDou-2/3
https://link.gale.com/apps/doc/A717937144/SCIC?u=vol_b92c&sid=bookmark-SCIC&xid=a996fbd1

Chao Chen & Guobin Chang - PPPLib: An open‑source software for precise point positioning using
GPS, BeiDou, Galileo, GLONASS, and QZSS with multi‑frequency
observations
https://www.proquest.com/docview/2473377902?pq-origsite=gscholar&fromopenview=true&sourcetype=Scholarly%20Journals