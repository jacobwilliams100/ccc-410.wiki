# Progress Report 5 - Dynamic Loading of KML files

This step, I completed much of the work for the HTML/JS front end. The purpose of this element is to present the user with a list of flights that updates dynamically as more .kml files are uploaded to the web directory. Clicking on an element in the list will open the flight in the interactive map I created in [Progress Report 3](https://github.com/jacobwilliams100/ccc-410/wiki/Progress-Report-3). 

Through my research, I realized that native JavaScript on its own would not provide the functionality to interact with the web directory in a dynamic way. I had some experience with node.js, a server-side JavaScript runtime environment from a web development class I took at George Mason University, so I chose to use that to allow the flight list to be updated dynamically. It can do this because it has a file system module to allow it to read directories (on the fly) and serve files from those directories. I also decided to use the express.js web framework to make it easier to handle HTTP requests.

Both of them required installation on the test environment

![image](https://github.com/user-attachments/assets/f1279517-2a11-4978-8dc0-673042a197df)

## index.html

This required the creation of a new index file with the following requirements:

* Landing page for the application

* Fetches list of KML files from the web directory

* Each KML file creates a link which will pass the selected KML file via URL query to the map.html (the old index.html we created before)

* Good aesthetic design

With some help from AI, I wrote a functioning version of the index page, [index.html](https://github.com/jacobwilliams100/ccc-410/blob/main/index.html)

## map.html

This will be based on the interactive map I created in [Progress Report 3](https://github.com/jacobwilliams100/ccc-410/wiki/Progress-Report-3). The difference is:

* It must dynamically load the KML file based on the link the user clicked on (intead of a hardcoded file)

* It must automatically focus on the general area of the KML file's markings (flight location, in practice) instead of a hardcoded set of coordinates

With some help from AI, I modified the original index.html, creating [map.html](https://github.com/jacobwilliams100/ccc-410/blob/main/map.html), which achieves these goals

## server.js

We also must create a backend script to handle the dynamic requests, and designate how HTML can interact with directories. This is [server.js](https://github.com/jacobwilliams100/ccc-410/blob/main/server.js)

## Testing

Starting up the server

![image](https://github.com/user-attachments/assets/508452b6-aca1-4700-ab7f-8341bca0c279)

It populates a list of links with every kml file in the directory

![image](https://github.com/user-attachments/assets/c0e2e62f-6ecc-4361-be30-fc1ac942b1e4)

![image](https://github.com/user-attachments/assets/d7e74d72-9baa-48b3-a65c-a9a209096d7d)

### Problem: Lack of flight logs for testing

Unfortunately, the day I was putting this together, my drone had a firmware update. Unbeknownst to me, updating the drone firmware clears the logs from the drone, deleting the flight records I had recorded over the recent weeks. This is not a massive problem, but it wasn't viable for me to run out and do additional flights just to have testing data. So for this proof of concept, I decided to generate some KML files artificially using Google Maps, which would allow me to test whether this part was working properly. However, this is something I should take note of when I am implementing 

![image](https://github.com/user-attachments/assets/363d184e-eb68-474d-a17c-02bb040c1c16)

![image](https://github.com/user-attachments/assets/a52ff419-824b-4de7-a4c9-7c3104dfcc63)

If we reload index.html, we can see the new .kml file has appeared on the list!

![image](https://github.com/user-attachments/assets/963e5bb7-7620-4c52-bd15-4582ae8e773f)

And if we click on the links, we get to the new map.html, and it automatically focuses on the area of the map markings (in real-world practice, the flight path!)

![image](https://github.com/user-attachments/assets/57ce631e-14b9-4cc9-a5ab-76102ce7cd9e)

![image](https://github.com/user-attachments/assets/41162ce2-83ce-48b7-8e78-9fc15c616079)

## Interactive site

If you want to see the site for yourself, you should be able to visit it, as long as you are on the Champlain College network, at:

http://192.168.199.130:3000

## Implications for Continued Development

The necessity of node.js will probably make it more difficult to implement Dronenex.us as an AWS static webpage. Based on my research, it will still be possible, using AWS Lambda functions, a way of running small scripts in AWS without conventional servers. I also need to be more mindful about accidentally deleting flight logs when I update the drone's firmware. It also means I need to do some more flights soon to collect more logs for testing.

### Next things to work on

* Further improving aesthetic appearance of html site

* Automating potdroneflightparser log conversion (working on this but not much to show yet)

* Getting html site to work as an AWS static webpage by porting javacript code over to Lambda

* Collect more flight logs

* Implementing video playback

