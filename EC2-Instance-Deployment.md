Deployment on AWS EC2

Step 1 Load the Aws Learners Lab Instance and start the lab and search for EC2 and click on Launch Instance
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741249389/Ec2Image1_gesog8.webp)

Step 2  Configure the EC2 Instance 
Setup the name of server and select the OS as "Ubuntu"
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741249388/Ec2Image2_vkf3ce.webp)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741249389/Ec2Image3_wszqp1.webp)

Step 3 Select the Architecture as "64-bit Arm" and Instance type as "t4g.small"
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741249389/Ec2Image5_dgsvbu.webp)

Step 4 Create a new key Value Pair and Edit the Network settings
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741250345/Ec2Image17_yhqpwk.webp)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741249390/Ec2Image7_vglx9t.webp)

Step 5 Launch Instance
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741249391/Ec2Image9_i2kio7.webp)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741249391/Ec2Image10_kd7c9a.webp)

Step 6 Open the Terminal And Run the following commands
Copy these commands from the EC2 SSH Client an Ubuntu terminal will launch
"chmod 400 "your-key-value-pair-file.pem"
"ssh -i "your-key-value-pair-file.pem" [ubuntu@ec2-35-173-205-36.compute-1.amazonaws.com](mailto:ubuntu@ec2-35-173-205-36.compute-1.amazonaws.com)"
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741249392/Ec2Image12_vdiwwc.webp)

Step 7 Run these command to Install docker and pull the image and Launch an Instance on EC2 server

"sudo apt install docker.io"
"sudo docker pull your-username/project1:latest"
"sudo docker run -p 80:80 your-username/project1:latest"

![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741249394/Ec2Image13_eqc8at.webp)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741249394/Ec2Image15_vnpunw.webp)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741249394/Ec2Image16_smqdp4.webp)

Step 8 Copy the public IP and launch the website

![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741251171/PublicIp_efij4p.webp)


Attaching the screenshots of hosted static website

Home Page

![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741251245/website1_jatqnp.webp)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741251246/website2_iymhhf.webp)

Login & Sigup Page


![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741251246/website4_obnmng.webp)
![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741251247/website5_zopthg.webp)


About Us Page

![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741251247/website3_wl6hdi.webp)

Contact Us Page

![](https://res.cloudinary.com/dkywed6i2/image/upload/v1741251475/website6_sbmrem.webp)