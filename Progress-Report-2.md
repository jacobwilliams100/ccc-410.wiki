# Cloud-Based Drone Flight Logging Progress Report 2

## Installing potdroneflightparser on Ubuntu

Windows is expensive and resource-intensive to use on AWS, so we will be figuring out how to install potdroneflightparser on a graphical Ubuntu distribution, **Xubuntu 24.04**

Downloading Xubuntu iso

![image](https://github.com/user-attachments/assets/261f1631-48e4-4f9c-aaf8-4b5756a10d0d)

Starting up VM

![image](https://github.com/user-attachments/assets/58ae19e4-9cc7-49b3-a952-3b3d770905ca)

![image](https://github.com/user-attachments/assets/5317c258-9cc9-4dd5-9b5c-940e56ef9573)

Because it is a Python program, we can actually run it directly without compiling. We download the tarball of the source code

![image](https://github.com/user-attachments/assets/a5b30991-bfa2-42b5-a291-923b6a838c94)

untar'ing the source code

![image](https://github.com/user-attachments/assets/0d3c40fb-2d4a-4d10-bc86-779ee737b19a)

### Changing python version to 3.11

potdronflightparser is dependent on an old version of python (version 3.11) so we need to switch our python version to that first.

![image](https://github.com/user-attachments/assets/fa0245c1-b238-4eea-bda3-356c323f82cb)

We install deadsnakes ppa as a way of getting old python version

![image](https://github.com/user-attachments/assets/aa15f99f-ef16-4d1b-95f9-3461f73077d9)

![image](https://github.com/user-attachments/assets/3f3096d0-232d-4d08-b75c-4ffd9aab973a)

We also need ```python3-venv```

![image](https://github.com/user-attachments/assets/f9092b49-fba8-4cdd-a14f-4e2a00d2420e)

Changing default python version to 3.11

![image](https://github.com/user-attachments/assets/7dfe9535-67a1-4b2b-986c-fe4110a7286e)

![image](https://github.com/user-attachments/assets/c4f8a527-467e-409a-b6f1-b6903165b059)

Updating pip because we need this.

![image](https://github.com/user-attachments/assets/eea86482-b60a-45ed-bdab-10f77a81a53d)

### Installing potdroneflightparser

Installing dependencies

![image](https://github.com/user-attachments/assets/55d48b7c-ba15-4d68-aaec-4894b0862b81)

Try starting up the program

At this point, I got an error that I couldn't figure out how to solve, so instead I tried repeating the above steps on a distribution that comes with python 3.11 by default, **Ubuntu 23.10**

![image](https://github.com/user-attachments/assets/6b41526d-5cdb-4f69-b936-024322df47ea)

![image](https://github.com/user-attachments/assets/247029f9-3f39-4a94-a243-20418c2225b4)

Installing requirements...

![image](https://github.com/user-attachments/assets/36b7e289-7104-4691-8491-516f7f327875)

![image](https://github.com/user-attachments/assets/da90eccb-7827-4cb7-9d17-3775dab9048a)

bingo!

![image](https://github.com/user-attachments/assets/6cb1ce3e-00b7-4ac7-aaf4-15fbfdc3858d)

Uploading a couple logs to google drive (for now) for testing

![image](https://github.com/user-attachments/assets/6246b1a4-682c-4b22-8d4c-2f5f64501731)

Downloading logs to Linux VM

![image](https://github.com/user-attachments/assets/43501f01-0500-4f2e-8a80-173f7e14d13e)

Importing Flight log to potdroneflightparser

![image](https://github.com/user-attachments/assets/38095c9f-0a20-448a-a6fe-6db93857660e)

![image](https://github.com/user-attachments/assets/901dbb98-e9b7-470e-80a3-64cf952989b2)

Viewing logs

I can view information about a flight I took over at Shelburne Bay Park yesterday

![image](https://github.com/user-attachments/assets/1dc022a4-5141-4f26-8611-77dadd7d1c38)

Exporting data as KML

![image](https://github.com/user-attachments/assets/2c095bb5-23f6-4bba-a920-da685c97b945)

# Key takeaways:

The existence of KML files has changed how I think the backend should work. It allows potdroneflightparser to export the flight log as a set of lines on a map, meaning that we do not need to develop this part ourselves. I no longer think it makes sense to store the flight logsin a database format, and instead, I think they should be stored in a network file share or perhaps an AWS S3 bucket.

## Next Steps:

I want to focus on creating a webpage that will load a flight log (in kml format) and display the path on a map. For now, I will hardcode an area for it to focus on, but eventually, it should be able to automatically decide where to focus based on the relative locations of the coordinates in the KML file. Something simple, like centering the map of the controller location with boundaries of two miles in each direction probably makes sense considering this drone only has a range of a couple miles anyway.

