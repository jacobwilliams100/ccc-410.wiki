# Progress Report 8 - Fixing remaining issues with Front-end and Back-end

## Unit Conversions

As stated in [Progress Report 7](https://github.com/jacobwilliams100/ccc-410/wiki/Progress-Report-7), I had been dealing with an issue with the web frontend overestimating flight speeds. The max flight speed would show as 80km/h or higher, which is far in excess of the Potensic Atom's advertised max airspeed on 16 meters per second (or 58 km/h). I figured out what was wrong. I was double-converting the data. Because potdroneflightparser was designed to function as a standalone program, it converts the raw airspeed from the logs (in meters per second) and converts it to miles per hour, which I mistakenly believed were kilometers per hour, and converted again, multiplying by 1.6. This resulted in the inflated speed values. To solve this issue, I modified parser.py to not include any unit conversions, instead keeping the raw speed measurement (in meters per second) and handled the unit conversion to mph on the web side, in map.html.

### Testing unit conversions

After figuring this out and implementing the fix, I did some test flights where I flew in a straight line and wrote down the airspeed so I could make sure it was processing them correctly.

Video mode (2 meters per second or 13.4 miles per hour)

![image](https://github.com/user-attachments/assets/417b8360-27df-40f7-9761-076f41cf5217)

Normal mode (10 meters per second or 22.4 miles per hour)

![image](https://github.com/user-attachments/assets/56183869-da46-43fa-92c4-9de8f393a631)

Sport mode (16 meters per second or 35.8 miles per hour)

![image](https://github.com/user-attachments/assets/43b1e8ad-2b5a-4cc7-818e-ab2d409e72c3)

In each mode, the max speed recorded during flight closely corresponds to the manufacturer advertised top speed, so I conclude that it is working properly.

### Testing altitude recording

I also decided to verify whether the max altitude metric was being recorded properly. I performed some short flights where I ascended to 100, 200, and 400 feet to ensure the program was processing the logs correctly.

100 ft

![image](https://github.com/user-attachments/assets/808580df-daae-4348-bf71-b0c4e5911eb7)

200 ft

![image](https://github.com/user-attachments/assets/3d99e142-838a-4f3e-9c50-1c4851028c5c)

400 ft

![image](https://github.com/user-attachments/assets/cb839c01-df9b-4e56-b8af-ea5df2853011)

These tests verified that the max altitude metric was being recorded correctly.

## Video Processing

With the log processing effectively finished, I decided to move on to the video processing. Compared to the flight logs and associated metrics, this was much easier to implement. This is because the Potensic Atom stores its videos in MP4 format, which is an extremely common industry-standard video format, meaning that minimal processing is required for this part. The difficult part was getting the web frontend to correctly associate videos with flight logs.

The recording action is independent of takeoff and landing, so it may be impossible to match flights to videos 1:1 if the user does not retrain their usage somewhat. I see no practical way around this, so I have chosen to constrain user behavior somewhat in order to make this issue solvable. For the sake of matching videos to flight logs, I will assume the recording starts near the time of takeoff, and ends near the time of landing. In real-world operation, a video recording may only last for a very small portion of a flight, or a single video may span multiple takeoffs and landings. In the user documentation, the user will be instructed to align their recordings with takeoff and landing as closely as possible.

As long as the videos are recorded with these guidelines, the video files may be matched with flight logs based on video duration (by comparing to flight duration) and creation timestamp (by comparing to landing time). To implement this, I modified dronenex.py to extract metadata (using the MoviePy Python library) from video files that enter the uploads directory, and save it in ```/kml-viewer/public/videos/video-metadata.json``` and then move the video files to the ```/kml-viewer/public/videos/``` directory as well.

![image](https://github.com/user-attachments/assets/5214ce36-90a8-4af9-b8f8-38ff18ea45c8)

Then, modifications were made to ```server.js``` to compare the metadata of the mp4 video files to the metadata of the .kml files in the ```/kml-viewer/kml/``` directory to associate video files with flight logs. It uses an algorithm that chooses a log file based on duration, and if multiple logs are close, it decides based on end time, comparing the video's timestamp to the landing time of the flight logs.

![image](https://github.com/user-attachments/assets/0abefab4-5ad4-4355-ac1f-729b1f537abf)

This method has correctly associated video files with flight logs based on the tests I have done so far. I also modified index.html to show an icon for logs that have an associated video.

![image](https://github.com/user-attachments/assets/da041992-d7b3-42b1-a861-69b099425435)

## Implementing Video Playback and Other Improvements to map.html

After implementing the video and flight log matching, I needed to give map.html a way to display these videos. I implemented another menu on this screen, in the lower right corner to play the log's matched MP4 video recording (if it exists). It also shows the video's resolution and framerate, because these metrics change based on the user's recording settings. There is also an option to download the file directly!

![image](https://github.com/user-attachments/assets/260c68af-57f3-4f24-aeba-fdd9f1c03ec3)

The video can be made fullscreen, popped-out, or the menu can be collapsed if unneeded. 

![image](https://github.com/user-attachments/assets/0415295c-c4df-4f51-87c1-f85e721bf79b)


## State of the Project

With the completion of these steps, the back end and front end components of this project are completely finished (aside from some finishing touches like the safety and about pages which I will do later). These together were the most significant portions of the project, and I can move onto the other (comparatively smaller) aspects, the mobile upload package and the cloud deployment. It has taken a long time to get to this point, but I am confident I am on track to finish this on time.

### Next Steps

* Implement and Document Upload System
* Create cloud environment and deploy Dronenex.us to it
* Implement HTML login, either with Apache mod_auth_basic or Lambda function