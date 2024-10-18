# Methods for Implementing Cloud-Based Flight Logging for Ultralight Hobbyist Drones

## Building infrastructure on AWS

I have chosen Amazon Web Services (AWS) as the public cloud platform for this project because it is versatile and I have substantial familiarity with using it. I minored in cloud computing at Northern Virginia Community College, and took multiple classes focused on AWS. We will use AWS to implement a small virtual network to host this service, consisting of...

* A virtual router using AWS VPC
* S3 Bucket for storing raw flight log binaries and video footage uploads 
* Single subnet containing 2 EC2 VM instances...
  * 1 backend server (probably Linux) that processes flight log binaries stored in an S3 bucket and converts them into readable data on...
  * 1 frontend LAMP stack 
    * Running Linux
    * Apache Web Server
    * MariaDB database for storing flight log data
      * Or alternatively, we will consider the use of Amazon RDB, the AWS managed RDB service
    * PHP for displaying flight log data on the web server

## Developing automatic upload system

### Flight Log Binaries

We need to develop a way to automatically upload flight log bin files from the user's Android phone to an AWS S3 bucket for storage. It will need to automatically detect the creation of new. We will strongly consider using an app such as AWS S3 Transfer or FolderSync to handle this automatically. Ideally, the phone should wait until it has wifi to upload, so that it does not waste data.

### Video Footage

As for video footage, this is trickier, since the Potensic Atom stores video in an onboard MicroSD card. We need to explore if it is possible to get the drone to save video to the phone instead, or perhaps implement a system which takes a screen recording of the phone's screen and saves it instead (since the drone controller uses the phone as its screen). If these turn out to be nonviable, the video files will need to be uploaded manually and linked to the corresponding flight data using time and date metadata.

## Gaining Familiarity with potdroneflightparser

Because the two commercial products that implement this are enterprise products generally unsuited for hobbyist use, we have chosen to proceed with creating our own platform with simple design and features aimed at ultralight hobbyist pilots. However, we were impressed with the progress Koen Aerts made in deciphering Potensic drone bin log files and processing them to display on a map, so we will plan to use his open-source project potdroneflightparser to handle the back-end processing for this project. I want to do some more testing, and just playing around with the program to gain experience using it before trying to modify or build functions on top of it.

### Developing Support Scripting

To do this, we need to figure out a method for getting potdroneflightparser to process new flight logs as they are uploaded, and getting the processed flight logs stored in a SQL (MariaDB) database for the frontend server to display. I think Linux Bash scripting would be a good place to start with this.

## Developing website

The frontend will host a relatively simple, user-friendly website using Apache and PHP. Users need to be able to log in with username and password, and get to a homepage which includes a list of flight logs sorted chronologically. Clicking on a flight log will bring them to a page which shows the path of the flight on a graphical map. The flight's page will also have video playback for the flight. The backend will somehow need to link the video to the flight log, probably using time and date metadata. Lastly, the user should be able to download the video and the human-readable flight data from this page.

### Syncing flight log to video playback

If possible, we would like to develop a system which would play the video in sync with a dot on the map showing the drone's position. I do not know how to implement this yet but we will explore options.

## TLS/SSL Encryption for the frontend server

Becuase this is a cloud-based system intended to be accessed from anywhere, it will need to utilize HTTP over the internet, meaning it should be encrypted. To do this, we will implement TLS/SSL encryption for the Apache web server on the frontend. We think the best way to do this would be with a free certificate issued by Let's Encrypt because this isn't a commercial product and it is free and simple to set up compared to other Certificate Authorities.

# References

Matt Adorjan - AWS Routing 101 - https://medium.com/@mda590/aws-routing-101-67879d23014d

GitHub - koen-arts/potdroneflightparser https://github.com/koen-aerts/potdroneflightparser

Amazon Web Services - Uploading to Amazon S3 directly from a web or mobile application - https://aws.amazon.com/blogs/compute/uploading-to-amazon-s3-directly-from-a-web-or-mobile-application/

DigitalOcean - An Introduction to Let's Encrypt - https://www.digitalocean.com/community/tutorials/an-introduction-to-let-s-encrypt