# Porting Backend and Frontend to AWS cloud

My limited attempts to convert parts of the frontend and backend to more efficient serverless functions and containerized services have not been successful so far, and I am running out of time. However, I still wanted to get a version of Dronenex.us into the cloud as a functioning proof-of-concept, so I decided instead to replicate my testing environment as closely within AWS as an EC2 virtual machine. After some offline testing with different memory and processing configurations, I decided that the AWS EC2 instance type **t2.medium** would me most suitable for this application.

**t2.medium specs:**
* 2 vCPUs
* 4 GB RAM
* Hourly on-demand cost: $0.0464

This instance gives performance similar to a low-end laptop PC (enough for this application) while remaining affordable.

I initially tried exporting my testing VM as a .ova file, uploading it to an AWS S3 Bucket, and importing it as an EC2 Amazon Machine Image (AMI) but I received a warning that the VM's kernel version was unsupported.

![image](https://github.com/user-attachments/assets/ad634c8d-878c-47cd-a7f3-8d377703e30a)

I did not feel confident rebuilding my environment from scratch in a CLI-only environment, so I decided instead to license a minimal build of **Ubuntu 22.04** AMI from SilverLining. This build seemed very similar to the re-implement everything from my testing environment, so I picked it as a necessary convenience. I could have built my own from scratch, but speed is a necessity at this stage

![image](https://github.com/user-attachments/assets/e4fa1753-77c2-41fb-89cd-6d72d230d5c9)

I spin up this instance on a t2.medium.

![image](https://github.com/user-attachments/assets/d4301a5d-d200-425a-991b-a831c6436f58)

And I configure security rules to allow only HTTPS (for web access) and RDP (so I can configure it remotely). After configuring, I will be disabling RDP access.

![image](https://github.com/user-attachments/assets/2ee6e40f-91c5-4823-9ec0-7d1cecb9a586)

After spinning up the instance, I used Remote Desktop to connect in and begin configuring the instance to replicate my test environment.

![image](https://github.com/user-attachments/assets/94c6e609-b100-451c-8729-ec8dd8d67a54)

Installing Python 3.11 and other prerequisites.

![image](https://github.com/user-attachments/assets/07124594-2bd7-4e43-a7ee-091f62f4b91f)

Moving frontend and backend to cloud VM using Google Drive.

![image](https://github.com/user-attachments/assets/ecf27678-29e3-4493-ba13-9761b5b63b6b)

Installing and starting python backend.

![image](https://github.com/user-attachments/assets/1dcf723c-3962-4b21-b85e-aed4205f7457)

This line in dronenex.py must be adjusted to match the user running the program. 

![image](https://github.com/user-attachments/assets/5fe15eb3-40c4-42d2-8781-b55af693569a)

Starting the frontend.

![image](https://github.com/user-attachments/assets/458e363d-99c3-4c30-9ee8-7b2fd6ce8b7a)

# Setting up SSL/TLS with NameCheap and Let's Encrypt

The main point of putting Dronenex.us in the cloud was to make it accessible from anywhere. While technically I could have stopped here and just opened port 3000 for web access, I wanted to make this a little more legitimate, and decided to set up SSL/TLS for encrypted web traffic with a custom domain name. I always wanted my own website.

First, I finally purchased the dronenex.us domain! While Amazon offers domain registrar services in the form of Route 53, NameCheap offered me a better price, easier configuration, and faster route propagation.

![image](https://github.com/user-attachments/assets/79c509ba-b4a7-4315-b6ec-93eb2425d4ed)

Next, I configure the DNS from NameCheap's management interface.

![image](https://github.com/user-attachments/assets/8a736c9c-a110-47c9-ba33-f48ffa5e0fc9)

![image](https://github.com/user-attachments/assets/2ff09513-d290-4a0f-8e8e-34f6dc36be8f)

![image](https://github.com/user-attachments/assets/78be94df-e786-4445-a4eb-6c255a0dd9f1)

![image](https://github.com/user-attachments/assets/8460f2a9-c439-40fd-bae2-4487f38ee936)

![image](https://github.com/user-attachments/assets/901d94e6-d04d-46fb-bdf7-cac8145c3280)

# New Web Pages: About and Safety

For this report, I fleshed out the auxiliary pages **about.html** and **safety.html** and enabled the links between the pages. These pages do not add any functionality to the website, but they contain information that I believe is important to the project and should be included in an easily-accessible place.

about.html includes some brief statements about the purpose of the project, the creator's inspiration, and some messages of thanks to the creators of the hardware and software that made Dronenex.us possible.

![image](https://github.com/user-attachments/assets/2ea698c0-aa0c-4ac1-afa9-6e7251a4c5e3)

safety.html includes a set of ethical and legal rules for flying drones safely and keeping the pilot out of trouble. Bad pilot behavior reflects poorly on the drone community, so I decided this was worth including. It also includes a link to an external, unaffiliated site for finding locations to fly ultralight drones legally.

![image](https://github.com/user-attachments/assets/f8c0f232-2402-4136-8f97-77269c324cb3)

![image](https://github.com/user-attachments/assets/a5cce65c-923b-4402-9b02-7721e219ccd5)

# Login System

Because drone logs and videos contain poeple, places, objects, and locations that could qualify as personally-identifiable information, I decided to implement a login system for the web frontend. This involved the creation of a new page **login.html** that takes user input and authenticates the user using the **express-session** plugin too handle it. This way, users cannot access site content until they authenticate by logging in.

![image](https://github.com/user-attachments/assets/8211711b-103d-4d96-baec-4f84bc26097e)

# Upload System

Unfortunately, the Potensic Atom controller App PotensicPro does not store logs in the Android phone filesystem directory that I thought it did, and it stores them in a location that is inaccessible without a rooted phone. This makes my plan to implement automatic upload of new flight logs unfeasible at the moment. However, I still want Dronenex.us to fully function end-to-end, so I decided instead to implement a system where the user can manually upload their flight logs and videos to the frontend for processing. The page **upload.html** uses **multer** to transfer uploaded files to the ```/home/user/uploads``` directory which PotDroneFlightParser-DNXS watches for incoming new files.

![image](https://github.com/user-attachments/assets/ce3865c4-e503-4ff5-a810-7ee8cfa09532)

# State of the Project

With the implementation and testing of these features, Dronenex.us is complete. At least for the purposes of this class. Despite having to make some comprpmises at various stages, the end result achieves most of what I originally set out to do. As it stands, Dronenex.us handles the full end-to-end process of uploading logs and videos, processing them in the backend, and making them viewable in a convenient and secure web interface.