# Progress Report 6: Automatic Processing of Flight Logs

For this part, I focused on building out the Python backend for processing the zipped proprietary Potensic flight log binaries to Keyhole Markup Language (KML) files which the web frontend can display to users. As a reminder, the goals for the functionality of PotDroneFlightParser-DNXS are:

* Automatically detect when a new zipped log is uploaded to a static directory
* Extract and load the zipped log file