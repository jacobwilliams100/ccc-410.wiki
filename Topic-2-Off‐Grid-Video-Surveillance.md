**Problem Statement**

Video surveillance systems rely on a constant supply of electricity and a reliable network connection via wi-fi or ethernet. For most applications, this is not an issue. However, how would one implement video surveillance in an off-grid setting, without access to electrcity or conventional internet connection. Perhaps one wants to monitor an off-grid cabin for trespassing, or monitor activity at a protected site on public lands. How could a security camera work without an electrical outlet? Many video surveillance systems now automatically store footage on the cloud. How could a system achieve this without a conventional on-grid wired or wireless ethernet connection?

**Proposed Solution**

I propose a video surveillance system that can function entirely off-grid by leveraging solar power and satellite internet. Both of these technologies have made impressive advancements in the last few years, and I believe they would be sufficient for a simple video surveillance system. Service providers such as Iridium, Viasat, and Starlink offer affordable, energy-efficient satellite internet access. The reliability and output of small solar panels have improved to the point that they are now viable for powering small electronic devices. Both of these technologies have the issue of relying on clear skies to function. So the solar panel(s) would need a battery to store excess energy so that the cameras and satellite hardware may function at night and during cloudy weather. Similarly, satellite outages can last hours, so there needs to be a system to upload stored recorded footage to the cloud when the satellite internet is available.

**Scope**

* Video surveillance system consisting of two cameras connected to a single board computer (such as Raspberry Pi)

* Satellite internet for SBC

* Solar panels with battery to power SBC and satellite hardware

* System to allow remote viewing of video feed from cameras

* System to record constant video footage and upload it to the cloud when internet is available

* Ability to detect motion and send alert via cloud, and if time allows, ability to detect humanoid 

**References**

CNET - Best Satellite Internet Providers for 2024 
https://www.cnet.com/home/internet/best-satellite-internet/

Tom's Hardware - How to Build a Satellite-Powered, Raspberry Pi Security Camera for Off-the-Grid Locations
https://www.tomshardware.com/how-to/build-satellite-powered-raspberry-pi-security-camera

Forbes - Best Off-Grid Solar Systems Of 2024
https://www.forbes.com/home-improvement/solar/best-off-grid-solar-systems/

Xiaoming Chen,  Zhaobin Xu, & Lin Shang - Satellite Internet of Things: challenges, solutions, and
development trends
https://cobalt.champlain.edu/login?url=https://www.proquest.com/scholarly-journals/satellite-internet-things-challenges-solutions/docview/2918726296/se-2?accountid=40345

Phazer Tech - DIY Smart Security Camera - Motion Detection With Image Processing in Python
https://www.youtube.com/watch?v=hObJf4YADLQ
