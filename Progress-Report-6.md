# Progress Report 6: Automatic Processing of Flight Logs

For this part, I focused on building out the Python backend for processing the zipped proprietary Potensic flight log binaries to Keyhole Markup Language (KML) files which the web frontend can display to users. As a reminder, the goals for the functionality of PotDroneFlightParser-DNXS are:

* Automatically detect when a new zipped log is uploaded to a static directory
* Extract and load the zipped log file
* Export the log to a different static directory in .KML form

All of this functionality (other than the automation of the process) is already implemented in PotDroneFlightParser, so the goal is to modify it to function without user intervention, and to strip out superfluous elements to save computing resources (especially the GUI elements). During this cycle, I did significant work on PotDroneFlightParser-DNXS and I have implemented a working version of this automatic workflow.

## Testing environment

I decided to keep working within the same testing environment, the **Ubuntu 23.10.1** VM that I have been using for frontend web development. For the release version, the frontend and backend will be separate servers, but for now, running them on the same system is more convenient for testing.

Up to this point, I had been using **NotepadQQ** and **Microsoft Visual Studio Code** for development of the web frontend. It is also the IDE I have used to create rudimentary Python programs in the past, so I figured it would be a good choice for this. However, Using VSCode with PotDroneFlightParser created all kinds of issues for me. While the program would run fine from the terminal, I could not get it to run without errors in VSCode. If I cannot run the program, then I cannot properly test my changes. I think it had something to do with it being unable to initiate the environment properly. I tried to troubleshoot it for a while, doing things like starting VSCode from directly within the environment and telling it to run Python version 3.11 (instead of 3.14) which allowed me to launch the program, but basic functions like importing logs would cause errors that would not appear when running PotDroneFlightParser from the Terminal.

![image](https://github.com/user-attachments/assets/8eaae760-de08-4d8a-a116-9327e454f52c)

I explained this issue to one of my friends (who is a skilled developer) who sympathized with having difficulty getting VSCode to work properly, as he encounters problems like this. He said that since this was a relatively small project in Python, then it might make more sense to use **PyCharm**, a simpler Python-specific IDE. I installed it using **snap** and with some very basic configuration (selecting the existing environment as the interpreter) it could run potdroneflightparser successfully as if I were running it straight from the terminal. Now, development could begin in earnest.

![image](https://github.com/user-attachments/assets/cd620854-118c-4b1f-b535-0763b00c6237)

![image](https://github.com/user-attachments/assets/093dfa07-38a9-48a3-8f26-4db895add699)

## Modifications to PotDroneFlightParser

### Automatic Detection of New Files

From here, I needed to figure out how to convert PotDroneFlightParser from manual loading of .ZIP log files (using a file selecter with input from user) to automatic loading whenever a new .ZIP log is moved to the /home/jake/uploads/ directory. This automatic detection of new files is not included in the stock version of PotDroneFlightParser, so I needed to figure out a way to implement this.

### Watchdog Library

To accomplish this, I decided to use **Watchdog** Python library instead of making a solution from scratch. It is a Python library that monitors file system events on the fly. It can help the program detect when new files have been added to the /home/jake/uploads/ directory so that it knows their names so they can be processed. Without this, we would have to manually implement polling and tracking for which files have already been accounted for.

### dronenex.py

In normal operation of PotDroneFlightParser, the user runs **main.py** to start the program. This is a fully-featured, multi-platform GUI program with an extensive feature set. In other words, there are a lot of features that are not relevant to the goals of Dronenex.us that can be stripped out. main.py references several other programs in the source code directory, some of which are necessary this application. These are the other necessary programs in the source code:

* parser.py (Includes the specialized logic for parsing the proprietary Potensic binary flight log data (GPS coordinates, speed, battery, etc) into more readable data)
* exports.py (Includes the logic for formatting the processed flight log data into a .kml file)
* common.py (Includes logic for converting units from the logs to standard metric units)
* db.py (Includes SQLite database functionality for temporarily storing log data before conversion to KML)
* enums.py (Includes handling for drone states from the log, like motor state, drone operational state, flight mode, etc)

However, these programs from the source code are not necessary:

* widgets.py (Only necessary for gauges, clocks, etc for the GUI portion of this program that is unused for this application)

With some help from my friends, and AI programming tools, I created a new program, **dronenex.py** to replace main.py for use in Dronenx.us, viewable [here in this repository](https://github.com/jacobwilliams100/ccc-410/blob/main/potdroneflightparser-DNXS/src/dronenex.py)

### headless_common.py

The **common.py** dependency for PotDroneFlightParser handles the logic for converting units from the logs to standard metric/imperial units of measurement. It includes some parts that have to do with settings meant to be changed in a graphical user interface, so I simply created a new version, **headless_common.py** which hardcodes some of these settings and simplifies its functionality. It is viewable [here](https://github.com/jacobwilliams100/ccc-410/blob/main/potdroneflightparser-DNXS/src/headless_common.py)

## Testing

Now that I have functioning versions of both the frontend and backend, I can do some workflow testing in my development environment. For now, I will set the export directly to ```/home/jake/kml-viewer/public``` which is the directory that my HTML/JS frontend serves files from.

I start up **dronenex.py** and **server.js**

![image](https://github.com/user-attachments/assets/db58c4c3-6de8-4c6c-a45a-610765d94b35)

![image](https://github.com/user-attachments/assets/4f248a80-342b-46db-a914-7107e68aab0e)

Then, to simulate a file upload from a mobile device, I move a Zipped Potensic Atom log into the ```/home/jake/uploads``` directory

![image](https://github.com/user-attachments/assets/bca73855-c286-4703-b9f4-bd62ca1d0880)

dronenex.py notices the new log, unzips it, loads it, and exports it as a kml in the ```/home/jake/kml-viewer/public``` directory

![image](https://github.com/user-attachments/assets/d76e5cd7-f52f-4349-aec1-a384045d4982)

If I navigate to the web index, I can see that a new entry for this new log has been generated

![image](https://github.com/user-attachments/assets/e9dfd202-cfdf-4045-8e74-123bb0014d2d)

Clicking on it shows the flight on the map, which I implmented in [Progress Report 5](https://github.com/jacobwilliams100/ccc-410/wiki/Progress-Report-5)

![image](https://github.com/user-attachments/assets/dfb3622e-b959-421f-b8c4-234449b86e2b)

So I have finally established a rudimentary workflow to build everything around.

# State of the Project

Overall, progress is slow at the moment, and there is still a lot of work to be done. I am not a skilled programmer, and I knew this part would be difficult and take a long time. One of my motivations for this is to learn more about software development, in Python specifically. However, the other parts of this program involve subjects I am much more familiar with (HTML/JS, Amazon Web Services) so I am certain that development will accelerate after I finish the Python back end processing software.

## Next Steps

The next things I want to work on:

* Develop the mobile upload package (GoodSync)
* Implement the logic for splitting each flight log into a separate file for each flight
  * By default, Potensic logs are recorded by day, with each log containing all flights from the day.
* Implement handling for video files
  * Matching videos to KML files based on timestamps