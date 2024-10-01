# Review of Prior Work on Open-Source GPS Navigation

There are several open-source implementations of GPS navigation already. This literature examines the major open-source programs that have implemented GPS navigation, and the ways they do and do not fulfill the goal set by selected topic.

The dominant product in the mobile open-source navigation space is OsmAnd, continuously developed by Victor Scherb and the open-source community. It uses maps from OpenStreetMap, an open-source collection of map data. It positions itself as an open-source alternative to proprietary navigation apps such as Google Maps and Apple Maps. OsmAnd allows users to view their position on an offline map and navigate a route to a destination using their phone's GNSS hardware. The app functions extremely well for navigation. However, despite the app being open source, it operates on a very limiting freemium model. Users can only download maps from the OsmAnd servers, and must pay for the premium version to download more than seven maps. Other desired features such as weather data are also locked behind a paywall. Secondly, it only works on Android and iOS. While Android is open-source, it is actually somewhat difficult to run a fully, or even mostly open-source software setup on a smartphone due to the reliance on proprietary hardware drivers. I want to create something that rung on an open-source distribution of Linux and is customizable without having to pay extra. [1]

Another project in this space is OpenCPN, developed by Dave Register and his team of open-source developers. Another free, open-source project, it implements GPS navigation for boating. It allows the boater to navigate using free and commercially-sold sea charts and their computer's GPS hardware. Unlike other options, it runs on desktop operating systems as opposed to mobile. It can even pull weather data from satellites, something I was looking into as a stretch goal for this project. One feature of note is that OpenCPN publishes builds specifically intended for Raspberry Pi [3]. As a commercial off-the-shelf low-power, portable hardware platform, I was already strongly considering this hardware platform. OpenCPN proves the viability of the Raspberry Pi for GPS navigation. However, nautical navigation is a different scope from this project, which is ground-based navigation [2].

Another project is Organic Maps, developed by a team of open-source contributors. Like OsmAnd, it uses the open-source OSM maps to implement GPS routing and navigation. It is a fork of MAPS.ME, a similar program that went proprietary. It is much simpler compared to OsMand, but does not hide any features behind a paywall. It runs on iOS, Android, and Linux, allowing for use in a wide range of hardware and software configurations, including open-source configurations. However, due to its simplicity, it is somewhat lacking in terms of customization. As fully open-source software that functions without a central web server, it could be modified to support the desired features like weather data and location logging [4].

## References

1. OsmAnd - OpenStreetMap Wiki https://wiki.openstreetmap.org/wiki/OsmAnd#Strengths_and_weaknesses

2. OpenCPN Chart Plotter Navigation https://opencpn.org/

3. OpenCPN - Raspberry Pi https://opencpn.org/wiki/dokuwiki/doku.php?id=opencpn:manual_basic:quick_start_guide:installation:rpi

4. Organic Maps - OpenStreetMap Wiki https://wiki.openstreetmap.org/wiki/Organic_Maps