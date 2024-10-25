# Cloud-Based Drone Flight Logging Progress Report 1

## Using potdroneflightparser on Windows

To start out, we will be familiarizing ourselves with using potdroneflightparser on Microsoft Windows. Eventually, we want to have this running on Linux, but there is no native Linux package. It runs but you need to compile it yourself, which I don't feel like doing yet, but this is the eventual plan. I just want to learn how to use the software using my personal computer environment first.

https://github.com/koen-aerts/potdroneflightparser/blob/main/docs/FlightLogViewer_Guide_2.4.0.pdf

Downloading software

![image](https://github.com/user-attachments/assets/370f82f3-a255-41aa-9542-58e69170a15b)

Extracting and installing

![image](https://github.com/user-attachments/assets/b75eba67-6c79-448a-8e06-5c8377f9e107)

![image](https://github.com/user-attachments/assets/c46b567c-020a-44e6-9330-5bcba7825703)

Successful installation and run!

![image](https://github.com/user-attachments/assets/2ba2fe78-27c6-47a8-b616-a846f53f9a8e)

Opening log binaries file (moved manually from phone's storage to PC using google drive)

![image](https://github.com/user-attachments/assets/a8e0f860-bad2-4166-abfa-06992b25f7ff)

It was able to load the log for a flight I did today over by the Colchester Causeway

![image](https://github.com/user-attachments/assets/05dbe571-1c52-4ef5-8456-0f52b51c73f9)

It decodes the log data into key metrics including distance, duration, altitude, battery, and more!

![image](https://github.com/user-attachments/assets/2d361b42-fe36-40ef-9945-02bd54a24fec)

And it draws the flight path on the map (from OpenStreetMap)

![image](https://github.com/user-attachments/assets/777b2221-ff96-4569-a120-d300345e2f8c)

We can also see this in a table view, exportable to excel or KML. This might be the key to getting the data in a format we can put into a relational database.

## Next Steps (where we can go from here)

* Compiling potdroneflightparser to run on lightweight linux distribution

* Analyzing potdroneflightparser source code to see how I can get it to output data for storage in database

* Figuring out a way to upload flight log binaries file from phone automatically