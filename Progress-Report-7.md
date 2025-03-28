# Progress Report 7 - Finishing the Web Frontend

It has been a while since I recorded a progress report, and I have implemented many changes since the last one. Since the last report, I have essentially finished the Python back-end and web front-end components. They still have some bugs and I still need to implement a few other features, but it is essentially feature-complete and ready to be deployed to the cloud.

## New index.html

Index.html has been completely visually redesigned to look more professional, aesthetically-pleasing, and more compatible with mobile devices. I chose this design because it looks futuristic and the grid background looks like a blank map. This page also no longer shows the KML file names directly, but instead interprets the filenames into an extended date and time format. I have also implemented links to the "About" and "Safety" pages, which will include information about the project and flying drones safetly, but I have not implemented them yet. There is also space for a logo, which my friend is designing for me.

![image](https://github.com/user-attachments/assets/137bab0f-3e2a-4d66-aaa2-f836445fb6b1)

## Log Splitting

![image](https://github.com/user-attachments/assets/77a4170f-f696-4263-a37d-1418c2479b1d)

This was the single most difficult part of the project. I had to make significant modifications to dronenex.py and exports.py to get it to recognize the starts and ends of flights in the unified log files so that it could split them into a new KML file for each flight. This took a lot of trial and error, help from friends and AI, and many failed revisions. Early versions would show the drone traveling dozens of miles because they were not delimiting the flights properly. Eventually, I figured it out, and it now generates a separate, properly-delimited KML file for each flight of a log. The KML names consist of a timestamp, showing the date, hour, minute, and second the flight concluded. This allows index.html to convert these names into human-readable hypertext links for the list of logs.

## Improvements to map.html

Massive improvements were also made to map.html. It properly displays the split logs from each flight, retaining the red line showing the flight path. Upon loading the page, it centers the flight path on the map, with a reasonable zoom level depending on the geographical bounds of the flight path. Previously, map.html displayed an icon (without a proper asset) for each individual recorded point on the map, which was unnecessary when the line already shows the flight path. I configured it to only display icons for three important points of the flight:

1. The drone's takeoff location
2. The drone's landing location
3. The pilot's controller location

![image](https://github.com/user-attachments/assets/867aa6c9-1ca9-4837-9685-818e3490cc34)

### Flight Information

I also implemented a "Flight Information" section in map.html. Currently, it shows the date and time of the flight (extracted from the KML filename), duration, distance, max altitude, and max speed. Duration was easy because these were included in the KML logs already (the drone records a timestamp and set of coordinates multiple times per second, so it can just subtract the last timestamp from the first one). Distance was a bit more difficult because it needs to add up the combined distance of all subsequent map points, but I figured that out as well. Altitude was realatively easy, but I needed to modify exports.py to extract this data from the SQLite processing database and include it in the KML files. The process for implementing max speed was similar to this. However, I am not confident that the max speed is correct because the max speed for several flights exceeds the Potensic Atom drone's advertised max speed of 15 meters per second (or 54 kilometers per hour). This may have to do with the onboard GPS not being 100% accurate, but this is something that I will be looking into.

![image](https://github.com/user-attachments/assets/c213d698-d950-4ae7-a87a-a6660a226fe3)

### Performance

After reducing the number of icons and adding proper assets for the few remaining icons, map.html performs much better, with flawless performance on every device I tested. My prediction ended up being correct; the excessive number of icons (without assets) overloaded the map and was causing poor performance in the old version.

### Icons

I used Dall-E AI to generate icon assets to represent takeoff and landing on the map. I am happy with them so far, but I think I will make them a bit larger.

![image](https://github.com/user-attachments/assets/4c48e008-1581-491c-8a53-a1fbe2dba8f1)

## State of the Project

Being completely honest, I am behind on this project. I was hoping to get close to completion in the last couple weeks of development, but some personal challenges came up that have taken up a lot of my time. But I believe that the most difficult part of the project is behind me, and while there is still a lot ahead, I am committing to increasing my efforts so that I can see this project to completion by the end of the semester. The remaining parts of the project (Working with AWS, writing documentation, Apache modules, Mobile file synchronization) are comparatively simple and straightforward to implement. I am confident in my ability to follow through on this.

### Next Steps

* Fleshing out About/Safety Pages
* Look into max speed issue
* Implement HTML login with Apache mod_auth_basic
* Implement video playback (may abandon this feature for now if it turns out to be laborious)
* Implement and Document Upload System
* Create cloud environment and deploy Dronenex.us to it
* Collecting more flight logs for demo/testing