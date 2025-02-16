# Progress Report 6: Automatic Processing of Flight Logs

For this part, I focused on building out the Python backend for processing the zipped proprietary Potensic flight log binaries to Keyhole Markup Language (KML) files which the web frontend can display to users. As a reminder, the goals for the functionality of PotDroneFlightParser-DNXS are:

* Automatically detect when a new zipped log is uploaded to a static directory
* Extract and load the zipped log file
* Export the log to a different static directory in .KML form

All of this functionality (other than the automation of the process) is already implemented in PotDroneFlightParser, so the goal is to modify it to function without user intervention, and to strip out superfluous elements to save computing resources (especially the GUI elements). During this cycle, I did significant work towards 
