# Discussion of Cloud-Based Flight Record Logging for Ultralight Hobbyist Drones

## Amazon Web Services

I have chosen Amazon Web Services (AWS) as the public cloud platform for this project because it is versatile and I have substantial familiarity with using it. I minored in cloud computing at Northern Virginia Community College, and took multiple classes focused on AWS. However, I am a fan of the self-hosted movement, and I believe that people should have the ability to control their own servers. Whether this means leasing servers from AWS, a different cloud provider, or using a home server setup.

## Dual Infrastructure

I want to open the possibility of Dronenex.us being ported to other platforms such as Google Cloud, or even a self-hosted home server environment. I plan on using some unique AWS features such as S3 Buckets and S3 Static Websites in place of additional VMs. Because of this, I am planning two separate "builds" of dronenex.us: a more efficient "AWS-managed" version that takes advantage of AWS managed services, and a "generic" version that uses standalone servers, so that it may be implemented on other platforms.

## Potensic Atom

While the idea of this project was based on the closure of DJI's Flight Record Sync platform, I am building this project around a different (and much less popular) drone model. This was a matter of convenience; at the start of this project, the Atom was the only drone model available to me for testing, and I feel the most comfortable piloting and using it. The Potensic Atom is comparable to the cheaper DJI models such as the Mini 2SE and Mini 4K. I recently acquired a DJI Mini 4k, and would like to make Dronenex.us compatible with this model too, eventually. This is something I will look into if I have time to add additional features.

## Android

Although some exceptions exist, most ultralight drones are controlled using the user's smartphone as the controller screen. Potensic Pro, DJI Fly, CFLY-GO, and other proprietary control apps typically have an iPhone version and an Android version. For now, I will focus on making Dronenex.us compatible with Android because I know the Android filesystem better, it is a somewhat more open platform in my opinion, and I currently do not own any iOS device for testing. This is another feature I will look into if I have time to add additional features.

## Video Recording Limitations

here is a hardware limitation relating to this with the Potensic Atom drone model. The drone can record at a framerate of 60 frames per second and 4K resolution, but can only take full advantage of these capabilities when recording to a microSD card onboard the drone. When recording remotely to the user's phone, the recording is limited to 30FPS and 720p. This is a limitation of the drone's transmission hardware which cannot be easily circumvented by any means I know of. While 720p30FPS falls significantly short of the drone's potential, it still allows for a clear and smooth viewing experience. If time allows, this project will implement a way to manually upload higher-resolution video footage from the drone's microSD card to the site.

## Domain Name

Ultimately, I hope that Dronenex.us is at least good enough that I can use it for my own hobbyist needs. For my personal instance of Dronenx.us, I plan to lease a domain name to enhance its' convenience and legitimacy. Vendors such as GoDaddy and AWS Route 53 lease domain at affordable prices. I will have the registrar configure their DNS service to associate the domain name with the Apache webserver's public IPV4 service (in the case of the "Generic" build) or the CloudFront distribution URL (in the case of the "AWS-Managed" build). That way, the site may be accessed by simply typing the domain name in any web browser. This makes the project easier to access, and easier to show others.