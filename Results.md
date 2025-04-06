# Final User Interface

## index.html

At this stage, the user interface for the web frontend (the only portion the user will interact with on a regular basis) is finalized. The index page has evolved from a minimal page with simple colors to an aesthetically-pleasing design with complimentary colors and a background designed to imitate the look of graph paper, the material for a blank map.

![image](https://github.com/user-attachments/assets/90de68aa-ea15-498c-9422-8c0e0b22e4b7)

The list is dynamically populated with a list of Keyhole Markup Language (.KML) files in the ```/public/kml/``` directory of the web server. The backend processor **PotDroneFlightParser-DNXS** places the KML files here for the frontend to serve. The files contain a date and time filestamp in their name, which the web server uses to turn the filenames into human-readable flight times.

The web server uses an algorithm to match uploaded videos (in the ```/public/videos/``` directory) to the .KML flight logs based on flight duration and landing time. If the server determines that a flight has a matching video, it inserts a red circular "REC" icon in its entry.

The only planned change for this page is implementing the finalized app logo in the upper-right corner. I am still waiting to receive the completed logo from my acquaintance at this time.

## map.html

![image](https://github.com/user-attachments/assets/01d11598-6334-48c9-b01a-0fdc7a2ba34f)

Clicking on an entry links to **map.html** with a parameterized query to load the .KML file corresponding to the flight. This page provides a detailed graphical representation of the flight details contained within the .KML file. The red vector lines connecting geographic coordinates overlay a map tile imported from OpenStreetMaps, am open-source digital map provider. The result is that the red line path shows the drone's flight path in real life. Upon loading the flight, map.html determines the initial boundaries of the map based on the geographic boundaries of the flight path.

![image](https://github.com/user-attachments/assets/51efa023-7089-4e2d-b48d-c10aeee90876)

Map.html also places three unique icons on the map, the drone's takeoff and landing locations, and the pilot controller's location. This is a significant reduction from previous versions of the page, where every location point had its own dot icon. This reduction in elements greatly improved visual clarity and performance. Whereas the controls were always laggy in the old version, this new version performs well on all devices tested so far.

The user can scroll around the map by clicking and dragging, and zoom in and out using the scroll wheel or onscreen zoom buttons.

![image](https://github.com/user-attachments/assets/d88c7ccd-1b8a-4a2f-9048-74e3d32ca37c)

The "Flight Information" pane in the upper right corner displays key metrics about the flight contained withing the .KML file including time and date, flight duration, distance traveled, maximum altitude achieved, and maximum horizontal airspeed. 

![image](https://github.com/user-attachments/assets/316e956a-b0d4-4b59-9e74-d3f40d9040f1)

If the web server determines the flight has a matching video file, it will add a video pane in the lower right corner of the screen. The user can watch this video within the pane. Because the Potensic Atom's camera has an adjustable video resolution in frame rate, it will tell the user these details about the file.

![image](https://github.com/user-attachments/assets/edf60713-70b8-4514-98c0-b93b2539c031)

The video can also be popped out, resized, or made fullscreen.

![image](https://github.com/user-attachments/assets/59a35ec3-a734-4888-ba2c-d2165b660a4d)

The video can also be downloaded via a button in the video pane, if desired.

![image](https://github.com/user-attachments/assets/98e74db8-6ca9-466a-a8a9-5d23be21fcf9)

Lastly, the pane can be collapsed if the user does not want to see it.

![image](https://github.com/user-attachments/assets/ebdb1722-949a-464c-afb2-1a6e88b7fa8d)

![image](https://github.com/user-attachments/assets/c8c4f4cb-890f-4156-82bf-f899803ecddc)

# Analytical Results

## Flight Metrics Testing

Getting the key flight metrics for the flight information pane to work correctly was a serious challenge. After implementing the fix for the double-conversion issue and moving unit conversions to the web front-end, I performed a set of field tests to ensure the conversions were working correctly.

To test airspeed conversions, I performed controlled flights at software-limited speeds to test the backend processing software.

![image](https://github.com/user-attachments/assets/b65b5628-4668-42c3-930a-7cc92af225ba)

Speed test in slow/video mode (2 meters per second or 13.4 miles per hour) - PASSED

![429194953-b907213f-0b41-420c-bf59-ce962743eee7](https://github.com/user-attachments/assets/e823eab6-df0e-4ead-bd9f-1636f2e14a7e)

Speed test in normal mode (10 meters per second or 22.4 miles per hour) - PASSED

![429195054-56183869-da46-43fa-92c4-9de8f393a631](https://github.com/user-attachments/assets/43c46f0b-f9a4-4c95-8bd4-9d0857baba2e)

Speed test in sport mode (16 meters per second or 35.8 miles per hour) - PASSED

![429195186-43b1e8ad-2b5a-4cc7-818e-ab2d409e72c3](https://github.com/user-attachments/assets/58f3f887-5056-4545-b8cd-ccf6624753c5)


In each mode, the max speed recorded during flight closely corresponds to the manufacturer advertised top speed, so I conclude that it is working properly.

I also decided to verify whether the max altitude metric was being processed properly. I performed some short flights where I ascended to 100, 200, and 400 feet, gauged by the controller's indicators to ensure the program was processing the logs correctly.

100 ft - PASSED

![429196339-808580df-daae-4348-bf71-b0c4e5911eb7](https://github.com/user-attachments/assets/1caf2782-37e1-454a-a1db-1e4bc8b419ba)

200 ft - PASSED

![429196625-3d99e142-838a-4f3e-9c50-1c4851028c5c](https://github.com/user-attachments/assets/71cb3d5f-3114-4635-9087-cf2efd27a677)

400 ft - PASSED

![429196692-cb839c01-df9b-4e56-b8af-ea5df2853011](https://github.com/user-attachments/assets/47b8eabb-2842-4fb4-ad03-357cb1d7f188)

These tests verified that the max altitude metric was being processed and converted correctly.

# Testing Results

## Testing different logs and videos for processing accuracy

![image](https://github.com/user-attachments/assets/bcc87da4-6e77-4184-9cf5-96e3082c496e)

So far, PotDroneFlightParser-DNXS has successfully processed three days of flight logs and two videos.

![image](https://github.com/user-attachments/assets/2bab4cd5-ebd9-4b7d-876a-81544222d952)

The current version has processed 35 out of 35 flight logs without errors or anomalies, indicating a 100% success rate so far, but more data needs to be collected to reach an adequate sample size.

![image](https://github.com/user-attachments/assets/31bcdad5-e2b9-4ee8-8a1b-73719a8d66bb)

Of the two videos tested so far, both of them were correctly matched to their associated flights. Similarly, more data must be collected ensure adequate functionality.

![image](https://github.com/user-attachments/assets/18f71c42-ecfd-43ec-b3b2-9d55cfc95b44)

Overall, the frontend and backend are functioning very well and are ready for implementation, but I want to collect more test data to ensure it continues to function properly.