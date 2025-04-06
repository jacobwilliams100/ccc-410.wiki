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

Getting the key flight metrics for the flight information pane to work correctly was a serious challenge. 

# Testing Results