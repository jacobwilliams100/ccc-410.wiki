# Methods for Implementing Cloud-Based Flight Record Logging for Ultralight Hobbyist Drones

## Dual Infrastructure

I have chosen Amazon Web Services (AWS) as the public cloud platform for this project because it is versatile and I have substantial familiarity with using it. I minored in cloud computing at Northern Virginia Community College, and took multiple classes focused on AWS. However, I want to open the possibility of Dronenex.us being ported to other platforms such as Google Cloud, or even a self-hosted home server environment. I plan on using some unique AWS features such as S3 Buckets and S3 Static Websites in place of additional VMs. Because of this, I am planning two separate "builds" of dronenex.us: a more efficient "AWS-managed" version that takes advantage of AWS managed services, and a "generic" version that can be implemented on other platforms.

The plan is not to offer Dronenex.us as a paid or free service to users, but rather to release a set of software and documentation to allow users to create their own personal instance of Dronenex.us using AWS or another platform.

### "AWS-Managed" build

* Physical android phone running PotensicPro and GoodSync
* 2 AWS S3 Buckets
  * 1 for storing raw flight logs and videos, which the user's phone uploads to directly
  * 1 for storing the web directory with processed and organized flight logs and video
    * Configured as static website
* 1 backend server running PotDroneFlightParser-DNXS to process and organize flight logs and videos
  * Ubuntu 23.10
  * 4GB RAM, 2 vCPUs, 30GB local storage for now
  * Not connected to the internet, only the two S3 Buckets

![aws drawio(1)](https://github.com/user-attachments/assets/0abb3017-4d3e-439f-b941-d90f40622a87)

### "Generic" Build

* Physical android phone running PotensicPro and GoodSync
* 1 virtual router using AWS VPC
* 1 subnet containing 3 EC2 VM instances, each running Ubuntu 23.10
  * 1 fileshare server, running SMB.
    * Two main directories, one for user's phone to upload raw flight logs and videos to, and one for the web directory with processed and organized flight logs and video
    * 2GB RAM, 1 vCPU, 30GB local storage for now
    * Internet-accessible for file upload
  * 1 backend server running PotDroneFlightParser-DNXS to process and organize flight logs and videos
    * 4GB RAM, 2 vCPUs, 30GB local storage for now
  * 1 frontend server running Apache with Leaflet and Leaflet-KML
    * 2GB RAM, 1 vCPU, 30GB local storage for now
    * Internet accessible for HTML viewing

![generik drawio](https://github.com/user-attachments/assets/37774c3c-1731-420b-92bb-b538032efc75)

## Automatic upload system

### Flight Logs

Potensic Drones are controlled using the proprietary PotensicPro app on Android and iPhone. This app saves the raw flight logs to a directory on the phone. Since I do not currently own an iOS device for testing, implementation will be limited to Android for the time being. GoodSync is a free multi-platform application for synchronizing local directories with cloud directories, and is compatible with Android, AWS S3, and SMB. GoodSync must be installed on the user's device and configured to synchronize the Android directory ```/Android/data/com.potensic.pro/files``` with the cloud log storage (AWS S3 Bucket or SMB share). It should also be configured to wait until the phone is connected to Wi-Fi, to avoid wasting mobile data.

### Video Footage

Similarly, the PotensicPro app stores flight video recordings at ```/Android/data/com.potensic.files``` on the controller phone. GoodSync should be configured to store the video files in a separate directory in the cloud storage. There is a hardware limitation relating to this with the Potensic Atom drone model. The drone can record at a framerate of 60 frames per second and 4K resolution, but can only take full advantage of these capabilities when recording to a microSD card onboard the drone. When recording remotely to the user's phone, the recording is limited to 30FPS and 720p. This is a limitation of the drone's transmission hardware which cannot be easily circumvented. For now, this reduced quality is fine. However, if time allows, I would like to add a feature for manually uploading higher-resolution video footage to the site.

## PotDroneFlightParser-DNXS Processing Backend

The more powerful, non-public-facing Ubuntu 23.10 VM will run a modified version of Koen Aerts' open-source Python application PotDroneFlightParser Flight Log Viewer. Python version 3.11 must be installed because it is the only version compatible. This version of Python comes packaged with Ubuntu 23.10 by default. PotDroneFlightParser is intended to be run as a standalone desktop or mobile application for viewing Potensic Atom flight logs. Aerts reverse-engineered the proprietary encoding for Potensic Atom ```.bin``` log files and created algorithms to convert them into standardized, relatively human-readable Keyhole Markup Language (.kml) files. KML files logically consist of a series of symbols of lines and symbols corresponding to geographic coordinates. PotDroneFlightParser will be modified to function as an automated backend server utility instead of a desktop application. I am more comfortable working with Python than any other programming language, which reduces the difficulty level for this aspect. The modified version will be called PotDroneFlightParser-DNXS.

### Automatic Workflow

PotDroneFlightParser-DNXS must be able to automatically detect when new flight logs have been uploaded from the user's phone to the storage (S3 Bucket or SMB), then begin the process of converting the logs into KML files. Normally, the user needs to do this manually using the graphical user interface, but this needs to be automated to function without any user interaction. Upon encountering new ```.bin``` files, PotDroneFlightParser-DNXS must open it, export to KML, then close it, and wait for the next log to come in.

### KML Manipulation

There are two problems with how PotDroneFlightParser stores KML files by default. Firstly, each day's flight logs are store are stored in one .kml file, no matter how many flights were completed that day. For example, if I completed 10 drone flights in one day, it would record all of the flights in one KML file, which is not ideal, because I want the web server to display each individual flight as an individual page. Therefore, an algorithm must be created to split each day's KML file into as many as there were flights that day, one for each flight.

The other problem is that, in my opinion, PotDroneFlightParser stores too many symbols in each file by default. For example, it records a symbol every time the drone's GPS records its location, which is several times per second. In my opinion, this is excessive for this application, because it already draws a line showing the flight path. Reducing the number of symbols will help with performance and visual clarity, so an algorithm will be created to remove all symbols except for:

* Lines showing drone's flight path
* Drone takeoff location
* Drone landing location
* Pilot's control location

Lastly, PotDroneFlightParse-DNXS will create a folder in the web directory on the cloud storage for each individual flight, where it will store that flight KML, along with the video file for that flight if it exists (a video is not recorded for every flight). It will match the video to the flight by determining which KML file's timestamp most closely.

### Performance Optimization

Because PotDroneFlightParser-DNXS is intended to run as a backend server utility, certain elements can be stripped away to reduce performance requirements. Once everything is working, I plan to remove UI elements because they are resource-intensive for the low-spec hardware that the back-end will run on. I also want to experiment to see if there is a performance difference between processing flight logs as they are uploaded versus processing them once a day at the same time every day.

## Web Frontend

The frontend portion of Dronenex.us will be a HTML website. The user will be able to view a chronological list of all flights stored on the site. Clicking on a link to a flight will bring the user to a new page which will show the drone's flight on an interactive map. The map will automatically center the pilot's phone location on the map, but the user will be able to pan around the map and zoom in and out. The page will also show statistics about the flight such as flight duration, max altitude, average speed, and battery consumption. If there is a video recording associated with the flight, the page will also allow the user to watch it. From this page, the user will also be able to download the flight log KML file and video if they desire.

My original plan was to store flight logs in a relational database and display them using PHP. However, my discovery of KML files made that plan obsolete, and I believe this will be possible using only client-side processing. I strongly prefer this option because it eliminates the need for a database and allows Dronenex.us to offload some performance load to the user.

For the "Generic" build, this will be achieved using a dedicated web server running Ubuntu server version 23.10 and Apache. This is a bit more involved, but offers more customization and finely-grained security controls with modules such as ```mod_auth_basic``` and ```mod_security```. This build also has the advantage of being easy to port to non-AWS platforms.

For the "AWS-Managed" build, this will be achieved using a static web site hosted out of an S3 Bucket, a proprietary AWS feature. It handles security using AWS security policies which are written in JSON. I have not yet implemented this beyond a very basic, insecure public "allow all" policy. This needs to be set up to only allow authorized users to read the site after logging in.

![image](https://github.com/user-attachments/assets/82f2c29a-ce70-4f37-943e-9c7738746960)

Lastly, the website will have an additional, static web page containing legal and safety information about flying drones, with links to where users can learn more about regional laws, find the locations of no-fly zones. This is to help encourage users to fly their drones in a safe and lawful manner, because when people break laws or fly drones unethically, it reflects poorly on the community.

# Javascript, Leaflet, OpenStreetMap, and Leaflet-KML

The client-side processing will be handled using Javascript, which allows web scripts to be processed on the client's device. Nothing needs to be added to the web directory to make it function on its own, as the user's web browser handles the Javascript portion of HTML sites.

The web directory must contain Volodymyr Agafonkin's open-source **Leaflet** library in its root directory. Leaflet is used for creating interactive maps with Javascript. Leaflet maps include controls like zooming and panning. It also works on mobile without any extra configuration.

A layer must also be added the the Leaflet map that links to a tile-based map provider such as Google Maps. This serves as the background to the lines and other elements from the KML files. It adds context to the elements, showing which geographic features the drone was flown around. I have chosen to use OpenStreetMaps because it is lightweight, aesthetically clean, and I respect its open-source nature.

Lastly, the web directory must also include Windycom's open-source Leaflet plugin, **Leaflet-KML** to allow Leaflet to draw a layer on top of the tile map layer to display the lines and elements from the KML file on top.

Together, this creates an interactive, intuitive, and aesthetically-appealing map showing the flight path of an individual drone flight.

I have implemented a flawed, but functioning version of this with [index.html](https://github.com/jacobwilliams100/ccc-410/blob/main/index.html).

It may be demonstrated at: 

http://dronenex.us-test.s3-website-us-east-1.amazonaws.com/

### Web Security

Because Dronenex.us handles personally identifiable information such as location data and video footage that could include identifiable locations and people, it is necessary to restrict website access to require an authenticated user login, and encrypt web traffic in-transit. The method for implementing this will be different for the "AWS-Managed" and "Generic" builds.

For the "AWS-Managed" build, this will be implemented with Amazon CloudFront, the AWS contend delivery network. Putting the website in a CloudFront deployment allows the addition of a serverless function between CloudFront and the website called a Lambda function. Using this, it is possible to implement some Node.js code to require the user to enter a hardcoded username and password to gain access to the site. In this environment, CloudFront handles SSL/TLS encryption automatically.

For the "Generic" build, this will be implemented differently. Apache has a module called ```auth_basic``` which will be configured to require users to authenticate by logging in before accessing the site. The username and password will be hardcoded in the ```.htpasswd``` file. Then the ```000-default.conf```` file will then be edited to restrict the entire site directory to the hardcoded user. To encrypt web traffic in-transit, the ```mod_ssl``` module will be edited to use a public SSL/TLS certificate obtained from Let's Encrypt.

## Domain Name

Lastly, I plan to purchase a web domain to improve the convenience and legitimacy of this project. This part is not necessary for the application to function, but it is something I want to implement out of personal interest. Vendors such as GoDaddy and AWS Route 53 will lease me a domain at an affordable price. I will have the registrar to configure their DNS service to associate the domain name with my Apache webserver's public IPV4 service (in the case of the "Generic" build) or my CloudFront distribution URL (in the case of the "AWS-Managed" build). That way, if I want to see my logs or show off this project to others, I can simply type the domain name in any web browser.

## Summary

The intial "Version 1.0" build of Dronenex.us has the following goals:
* User's phone automatically uploads flight logs and videos generated by PotensicPro to cloud storage (when connected to Wi-Fi) using GoodSync
* PotdroneFlightParser-DNXS is running on the backend server
  * automatically detects new log .bin files uploaded to cloud storage 
  * processses them into .kml files
  * deletes unnecessary elements from .kml file
  * splits the day's .kml file into a separate file for each flight 
  * places each in a separate folder of the web server directory on the cloud storage 
    * alongside the video file, matched by timestamp
* The web server hosts the website out of the cloud storage
  * Accessible via custom domain
  * Traffic encrypted with SSL/TLS certificate
    * From Let's Encrypt
  * Authentication with username and password
  * Page with sequential list of all drone flights
  * Clicking flight pulls up interactive map page which contains
    * Page has interactive map of drone flight
      * Using JavaScript, Leaflet, OpenStreetMap, and Leaflet-KML
    * Statistics about flight such as max altitude, top speed, distance traveled, etc.
    * Video playback of flight, if video was taken
    * Option to download KML file or video file (if available)
  * "Laws and Safety" page

Version 1.0 Limitations:
* Drone compatibility limited to Potensic Atom model
  * At the time I started this project, this was the only drone I owned
* Phone compatibility limited to Android
  * I do not have an iOS device for testing
* Video recordings limited to 720p and 30FPS
  * Limitation of Potensic drone hardware, probably no way to circumvent
* Official documentation limited to AWS deployment

## Stretch Goals

If time allows, these are some optional features I would like to implement:
* Support for other drone models (DJI, cFly, Autel)
* Support for uploading from iOS devices
* Official build information for other cloud platforms (Google Cloud, Azure, self-hosted home server)
* Weather data on flight page for flight's date, time, and location including wind, temperature, and humidity
  * Maybe possible using OpenWeatherMap API

## Works Cited:
Adorjan, M. (2016, October 9). AWS Routing 101. Medium. https://medium.com/@mda590/aws-routing-101-67879d23014d 

Agafonkin, V. (n.d.). GitHub: Leaflet. GitHub. https://github.com/Leaflet/Leaflet 

The Apache Software Foundation. (2024). SSL/TLS Strong Encryption: How-to. Apache HTTP Server Project. https://httpd.apache.org/docs/2.4/ssl/ssl_howto.html 

Beswick, J. (2020, September 14). Uploading to Amazon S3 Directly from a Web or Mobile Application. AWS compute blog. https://aws.amazon.com/blogs/compute/uploading-to-amazon-s3-directly-from-a-web-or-mobile-application/ 

Boucheron, B. (2017, July 19). An Introduction to Let’s Encrypt. DigitalOcean. https://www.digitalocean.com/community/tutorials/an-introduction-to-let-s-encrypt 

Ellingwood, J. (2015, August 10). How to Set Up Password Authentication with Apache on ubuntu 14.04. DigitalOcean. https://www.digitalocean.com/community/tutorials/how-to-set-up-password-authentication-with-apache-on-ubuntu-14-04 

hephalump. (2019, April 27). Basic User Authentication for Static Site Using AWS & S3 bucket. Stack Overflow. https://stackoverflow.com/questions/55874983/basic-user-authentication-for-static-site-using-aws-s3-bucket 

Koen-Aerts. (n.d.). GitHub: potdroneflightparser. GitHub. https://github.com/koen-aerts/potdroneflightparser 

Shehan, P. (2022, October 5). SSL Enabled with Apache and Certbot (Let’s encrypt). Medium. https://pramodshehan.medium.com/ssl-enabled-with-apache-and-certbot-lets-encrypt-3fda4ef92bbc 

Windycom. (n.d.). GitHub - Leaflet-KML. GitHub. https://github.com/windycom/leaflet-kml 