# Progress Report 8 - Fixing remaining issues with Front-end and Back-end and Deploying to Cloud

## Video Processing

## Unit Conversions

As stated in [Progress Report 7](https://github.com/jacobwilliams100/ccc-410/wiki/Progress-Report-7), I had been dealing with an issue with the web frontend overestimating flight speeds. The max flight speed would show as 80km/h or higher, which is far in excess of the Potensic Atom's advertised max airspeed on 16 meters per second (or 58 km/h). I figured out what was wrong. I was double-converting the data. Because potdroneflightparser was designed to function as a standalone program, it converts the raw airspeed from the logs (in meters per second) and converts it to miles per hour, which I mistakenly believed were kilometers per hour, and converted again, multiplying by 1.6. This resulted in the inflated speed values. To solve this issue, I modified parser.py to not include any unit conversions, instead keeping the raw speed measurement (in meters per second) and handled the unit conversion to mph on the web side, in map.html.

### Testing unit conversions

After figuring this out and implementing the fix, I did some test flights where I flew in a straight line and wrote down the airspeed so I could make sure it was processing them correctly.

Video mode (2 meters per second or 13.4 miles per hour)

![image](https://github.com/user-attachments/assets/b907213f-0b41-420c-bf59-ce962743eee7)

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