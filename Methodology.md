# Methods for Implementing Cloud-Based Flight Logging for Ultralight Hobbyist Drones

## Dual Infrastructure

I have chosen Amazon Web Services (AWS) as the public cloud platform for this project because it is versatile and I have substantial familiarity with using it. I minored in cloud computing at Northern Virginia Community College, and took multiple classes focused on AWS. However, I want to open the possibility of Dronenex.us being ported to other platforms such as Google Cloud, or even a self-hosted home server environment. I plan on using some unique AWS features such as S3 Buckets and S3 Static Web Pages in place of additional VMs. Because of this, I am planning two separate "builds" of dronenex.us: a more efficient "AWS-managed" version that is more efficient, and a "generic" version that can be implemented on other platforms.

### AWS-Managed build

* 2 AWS S3 Buckets
** 1 for storing raw flight logs and videos, which the user's phone directly uploads to
** 1 for storing the web directory with processed and organized flight logs and video
*** Configured for static web hosting
* 1 backend server running modified PotDroneFlightParser to process and organize flight logs and videos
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
** 1 backend server running modified PotDroneFlightParser to process and organize flight logs and videos
*** 4GB RAM, 2 vCPUs for now
** 1 frontend server running Apache with Leaflet and Leaflet-KML
*** 2GB RAM, 1 vCPU for now
*** Internet accessible for HTML viewing

## Automatic upload system

### Flight Logs

Potensic Drones are controlled using the proprietary PotensicPro app on Android and iPhone. This app saves the raw flight logs to a directory on the phone. Since I do not currently own an iOS device for testing, implementation will be limited to Android for the time being. GoodSync is a free multi-platform application for synchronizing local directories with cloud directories, and is compatible with Android, AWS S3, and Samba. We will configure this to syncrhronize the Android directory ```/Android/data/com.potensic.pro/files``` with the cloud log storage (AWS S3 Bucket or Samba share).

### Video Footage

Similarly, the PotensicPro app stores flight video recordings at ```/Android/data/com.potensic.files``` on the controller phone. 