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




 
