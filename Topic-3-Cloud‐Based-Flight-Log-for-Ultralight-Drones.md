
**Problem Statement**

As a hobby, I like to fly drones. In particular, I fly ultralight quadcopter drones, which weigh less than 250 grams. This category is attractive to hobbyists drone pilots such as myself because they are inexpensive and are exempt from many regulations, lacking the requirement for registration with the Federal Aviation Administration. Despite their small size and low cost, some ultralight drones contain some advanced features such as Global Navigation Satellite System (GNSS) positioning, high-definition cameras, and extended flight range of multiple kilometers.

Many pilots like keeping records of their flights using their drone's GNSS coordinates and related information. They also like recording video from their drone's onboard camera. DJI, the manufacturer of the most popular ultralight drones, included an optional feature called Flight Records Sync which automatically uploaded flight data and video to their cloud, where the pilot could view it from the mobile app or web browser later. It would show a flight path on a map, metrics about their flights such as max altitude and distance traveled, and allowed users to view flight video recordings saved there.

The hobbyist drone industry is dominated by Chinese manufacturers. This is especially true in the ultralight drone segment, where, as far as I can tell, every sub-250g drone available at retail is sold or manufactured by a Chinese company. This is because of low manufacturing costs and scale of supply chain. Due to the data and imagery these drones can record, they have become a topic of national security concern in the United States. For years, US lawmakers have threatened to ban the sale of hobbyist drones from the most popular manufacturer, DJI. To comply with political pressure, DJI shut down its proprietary flight record cloud, and reportedly deleted all records and video stored there.

However, this has left pilots without the functionality of cloud-based recording and viewing for flight records and video recordings.

**Proposed Solution**

I want to build a system that leverages a commercial clout platform to provide functionality similar to DJI's cloud. It will automatically upload flight record data and video recordings to the cloud platform, process them in some kind of backend system, and and allow the user to view them using a user-friendly webpage. The backend will convert raw flight data into a path visually displayed on a map, as well as provide key metrics about flights such as max altitude, distance traveled, and average speed. The web frontend should allow the user to view this data, as well as stream playback of the flight. If possible, the user should be able to do both at the same time if they desire, synchronizing the flight's video with its position on the map. The user should be able to download data and video recordings from the site. Lastly, the system must be secure, encrypting traffic with TLS/SSL only allowing authorized access to users with a valid username and password.

I no longer own any DJI drones, so I will be building this system around what I have, a Potensic Atom, but I would like the system to be compatible with other popular models if time allows.

**Scope**

* Cloud Server hosted on AWS
  * Versatile cloud platform that I am very familiar with
  * Storage for flight logs
  * Backend that processes log information into readable data
  * Frontend HTML website that allows user to view video recordings (and download them) and flight records on map
    * If time allows, ability to sync video to map position
  * System hardened against common security threats

* Simple phone application that automatically uploads flight records and video to cloud server
  * Hobbyist drones store flight logs and video recordings on phone
  * Compatibility with Android because that is what I own.
  * If time allows, compatibility with iOS 

* Compatibility with Potensic Atom drone model
  * Very similar to DJI Drones
  * Less pressure from lawmakers at the moment
  * Never had an official flight log cloud
  * I already own this model and I am most familiar with it
  * If time allows, expand compatibility to other drone models including DJI, FIMI, Autel, cFly

**References**

The Best Drones for Photos and Video - New York Times - Wirecutter
https://www.nytimes.com/wirecutter/reviews/best-drones/

Why China’s Dominance in Commercial Drones has Become a Global Security Matter - MIT Technology Review
https://www.technologyreview.com/2024/06/26/1094249/china-commercial-drone-dji-security/

Best Consumer Drones Not Made in China? (YDQA Ep 75) - Drone Launch Academy - Youtube
https://www.youtube.com/watch?v=4w2yy3yjzso

Global Times - Reported US delays on DJI Drone Ban 'Underscore Demand for Chinese Croducts'
https://www.globaltimes.cn/page/202407/1316167.shtml

DJI to Disable Flight Records Sync in the U.S. and Remove Thumbnail Previews Globally
https://viewpoints.dji.com/blog/dji-to-disable-flight-record-sync-in-the-us

DroneDJ - New DJI policy: No flight record syncing for US drone pilots
https://dronedj.com/2024/06/07/dji-drone-ban-flight-record/

DJI Help Center - How does DJI Fly/DJI GO 4 synchronize flight records? 
https://support.dji.com/help/content?customId=en-us03400006773&spaceId=34&re=ID&lang=en