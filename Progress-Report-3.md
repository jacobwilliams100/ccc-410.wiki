# Cloud-Based Drone Flight Logging Progress Report 3

We will continue using the test environment from [Progress Report 2](https://github.com/jacobwilliams100/ccc-410/wiki/Progress-Report-2) for this

## Setting up web server on Ubuntu

![image](https://github.com/user-attachments/assets/2a220b94-caff-4def-b788-3a44b5680b15)

![image](https://github.com/user-attachments/assets/15460121-1cee-4406-8639-44792a21d3f5)

![image](https://github.com/user-attachments/assets/bf4d0e1f-46c6-4f89-9553-5075c81e810c)

Downloading Leaflet (open source software for displaying KML files using HTML and JavaScript)

![image](https://github.com/user-attachments/assets/ee82feda-042c-4905-b6c1-b85f3b51a152)

Setting up web directory structure

![image](https://github.com/user-attachments/assets/baa84e28-3f1d-47ef-b5e5-30e6b5aeb0ca)

## Writing the HTML and JS code

I had ChatGPT generate a first draft for my page which I modified and built off to get what I wanted it to do

![image](https://github.com/user-attachments/assets/369b315d-9585-4664-b8f8-6954bf3e32f0)

![image](https://github.com/user-attachments/assets/6be6ec94-8810-4bbc-a600-195390772fe4)

## Testing

![image](https://github.com/user-attachments/assets/365869c2-fc07-41a8-a338-1d20f4a5c88d)

![image](https://github.com/user-attachments/assets/05252a80-af06-4b45-9ee7-a959e7eddcb6)

![image](https://github.com/user-attachments/assets/c788c0a9-ff6a-45a1-bf7e-8ebb410a6b10)

It partially works!

What works:

* Loading OpenStreetMaps background map

* Plotting line of drone flight on map

* Centering map around drone flight(s) on startup

* Map controls function correctly

Current Problems:

* Loading some symbols/markings properly

* It shows all of a date's flight maps on the same map (plan is to have a separate page for each individual flight)

* It is very slow (may have to do with excessive number of improperly-loaded Markers)

### Next Steps

* Troubleshoot the map markers issue

* Figure out how to improve performance

* Figure out how to get a different .kml file for each individual flight. May be possible by changing settings on the Android PotensicPro controller app, the potdroneflightparser backend, or by writing a python program that separates the KML file into individual KMLs for each flight.