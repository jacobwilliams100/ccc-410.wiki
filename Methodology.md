# Methods for Implementing Cloud-Based Flight Logging for Ultralight Hobbyist Drones

## Dual Infrastructure

I have chosen Amazon Web Services (AWS) as the public cloud platform for this project because it is versatile and I have substantial familiarity with using it. I minored in cloud computing at Northern Virginia Community College, and took multiple classes focused on AWS. However, I want to open the possibility of Dronenex.us being ported to other platforms such as Google Cloud, or even a self-hosted home server environment. I plan on using some unique AWS features such as S3 Buckets and S3 Static Web Pages in place of additional VMs. Because of this, I am planning two separate "builds" of dronenex.us: a more efficient "AWS-managed" version that is more efficient, and a "generic" version that can be implemented on other platforms.

### AWS-Managed build

* 2 AWS S3 Buckets
** 1 for storing raw flight logs and videos, which the user's phone directly uploads to
** 1 for storing the web directory with processed and organized flight logs and video
*** Configured for static web hosting
* 1 backend server running PotDroneFlightParser-DNXS to process and organize flight logs and videos
** Ubuntu 23.10
** 4GB RAM, 2 vCPUs for now
** Not connected to the internet, only the two S3 Buckets

### Generic build

* A virtual router using AWS VPC
* 1 subnet containing 3 EC2 VM instances, each running Ubuntu 23.10
** 1 fileshare server, running Samba.
*** Two main directories, one for user's phone to upload raw flight logs and videos to, and one for the web directory with processed and organized flight logs and video
*** 2GB RAM, 1 vCPU for now
*** Internet-accessible for file upload
** 1 backend server running PotDroneFlightParser-DNXS to process and organize flight logs and videos
*** 4GB RAM, 2 vCPUs for now
** 1 frontend server running Apache with Leaflet and Leaflet-KML
*** 2GB RAM, 1 vCPU for now
*** Internet accessible for HTML viewing

## Automatic upload system

### Flight Logs

Potensic Drones are controlled using the proprietary PotensicPro app on Android and iPhone. This app saves the raw flight logs to a directory on the phone. Since I do not currently own an iOS device for testing, implementation will be limited to Android for the time being. GoodSync is a free multi-platform application for synchronizing local directories with cloud directories, and is compatible with Android, AWS S3, and Samba. GoodSync must be installed on the user's device and configured to syncrhronize the Android directory ```/Android/data/com.potensic.pro/files``` with the cloud log storage (AWS S3 Bucket or Samba share). It should also be configured to wait until the phone is connected to Wi-Fi, so as not to waste mobile data.

### Video Footage

Similarly, the PotensicPro app stores flight video recordings at ```/Android/data/com.potensic.files``` on the controller phone. GoodSync should be configured to store the video files in a separate directory in the cloud storage. There is a hardware limitation relating to this with the Potensic Atom drone model. The drone can record at a framerate of 60 frames per second and 4K resolution, but can only take full advantage of these capabilities when recording to a microSD card onboard the drone. When recording remotely to the user's phone, the recording is limited to 30FPS and 720p. This is a limitation of the drone's transmission hardware which cannot be easily circumvented. For now, this reduced quality is fine. However, if time allows, I would like to add a feature for manually uploading higher-resolution video footage to the site.

## PotDroneFlightParser-DNXS

The more powerful, non-public facing Ubuntu 23.10 VM will run a modified version of Koen Aerts' open-source Python (version 3.11) application PotDroneFlightParser Flight Log Viewer. PotDroneFlightParser is intended to be run as a standalone desktop or mobile application for viewing Potensic Atom flight logs. Koen Aerts reverse-engineered the proprietary encoding for Potensic Atom ```.bin``` log files and created algorithms to convert them into standardized, relatively human-readable Keyhole Markup Language (.kml) files. KML files logically consist of a series of symbols of lines and symbols corresponding to geographic coordinates. PotDroneFlightParser will be modified to function as an automated backend server utility instead of a desktop application. I am more comfortable working with Python than any other programming language, which reduces the difficulty level for this aspect. The modified version will be called PotDroneFlightParse-DNXS.

### Automatic Workflow

PotDroneFlightParser-DNXS must be able to automatically detect when new flight logs have been uploaded from the user's phone to the storage (S3 Bucket or Samba), then begin the process of converting the logs into KML files. Normally, the user needs to do this manually using the graphical user interface, but this needs to be automated to function without any user interaction. Upon encountering new ```.bin``` files, PotDroneFlightParser-DNXS must open it, export to KML, then close it, and wait for the next log to come in.

### KML Manipulation

There are two problems with how PotDroneFlightParser stores KML files by default. Firstly, each day's flight logs are store are stored in one .kml file, no matter how many flights were completed that day. For example, if I completed 10 drone flights in one day, it would record all of the flights in one KML file, which is not ideal, because I want the web server to display each individual flight as an individual page. Therefore, an algorithm must be created to split each day's KML file into as many as there were flights that day, one for each flight.

The other problem is that, in my opinion, PotDroneFlightParser stores too many symbols in each file by default. For example, it records a symbol every time the drone's GPS records its location, which is several times per second. In my opinion, this is excessive for this application, because it already draws a line showing the flight path. Reducing the number of symbols will help with performance and visual clarity, so an algorithm will be created to remove all symbols except for:

* Lines showing drone's flight path
* Drone takeoff location
* Drone landing location
* Pilot's control location

### Performance Optimization

Because PotDroneFlightParser-DNXS is intended to run as a backend server utility, certain elements can be stripped away to reduce performance requirements. Once everything is working, 

The intial "version 1.0" build of Dronenex.us has the following goals:
* User's phone automatically

Version 1.0 Limitations:
* Drone compatibility limited to Potensic Atom model
** At the time I started this project, this was the only drone I owned
* Phone compatibility limited to Android
** I do not have an iOS device for testing
* 