# Cloud Deployment Proof-of-Concept

This step, I felt like working on something a bit different. I wanted to see if Amazon Web Service's S3 Static Web hosting feature could handle the prototype website as it exists now. If it works, It could potentially eliminate the need for a dedicated server host running Apache etc. Since I managed to eliminate the need for server-side scripting and databases, I think this would function as a static web page, Guess I'll find out.

Creating S3 Bucket storage

![image](https://github.com/user-attachments/assets/a42f22b7-bb12-4c01-b6d0-d5ef96ad6665)

Enabling Static web Hosting

![image](https://github.com/user-attachments/assets/6b95cff1-3ae1-4c5b-b167-ab6bfc8a56f4)

Using VMWare share to move prototype dronenex.us to host PC

![image](https://github.com/user-attachments/assets/5c5bddaf-0b92-482a-90cd-e836dc53c337)

Uploading to AWS S3 Bucket

![image](https://github.com/user-attachments/assets/0802cd08-8be0-4238-9939-b2230ea0f889)

![image](https://github.com/user-attachments/assets/469a7f4a-4659-4bed-8801-cd8761a24b97)

Enabling Static Website Hosting

![image](https://github.com/user-attachments/assets/475fb5ce-d2ca-411b-b20a-c452de4357b8)

Opening Access to Public

![image](https://github.com/user-attachments/assets/9249fadc-d171-4c3b-b17b-dca97042195f)

Editing Permissions Policy

![image](https://github.com/user-attachments/assets/6f33b16c-52dd-4fc3-8766-c47f29e371fe)

This will allow anyone to access this resource. This is okay for the test run, but the full version will be secure and require a login. I am just putting together a proof of concept for running this on the Cloud.

Testing cloud site

![image](https://github.com/user-attachments/assets/295e7ef2-ee1b-48b9-bfd7-b030861c8bb3)

![image](https://github.com/user-attachments/assets/bf848817-bca9-4dac-a860-e76c7a7404dd)

![image](https://github.com/user-attachments/assets/a6f10674-085e-46f1-a3df-8db17457f9f2)

It works! I can access it from any computer connected to the internet!

![image](https://github.com/user-attachments/assets/422b2e76-7a8f-48bb-8961-9fa668b0c16d)

* The old Marker issue is still present (I haven't made any changes to the site)

* It's still pretty slow, probably something to do with the improperly loaded markers. (but a bit faster than on the VM browser, I think the improved hardware helps a bit)

* It even works on Mobile!

![image](https://github.com/user-attachments/assets/4fe5ad7e-f39b-4e78-9a9c-ab6553492e07)

# Next Steps

By now, I have provided a proof-of-concept for each separate function of the software. The remaining work will consist of automating the process (automatic upload to AWS S3, automatic PotDroneFlightParser operation, automatic moving of files), improving the functions (particularly,the HTML/JS portion needs a lot of work) and improving security (TLS/SSL, limiting access to logged-in user). But I feel that I have a solid foundation on which to build out this project and I am excited to keep working on it!