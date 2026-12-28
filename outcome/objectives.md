3. Real-World Scenario
You have been asked to host the Mini Finance static website on AWS.

You will launch an Ubuntu EC2 instance, connect through SSH, install Nginx, download the application from GitHub, copy its files into the web server’s document root, and verify the website through the instance’s public IP address.



4. Learning Outcomes
By the end of this assignment, you will be able to:

Launch an Ubuntu EC2 instance in a public subnet

Configure security group rules for SSH and HTTP

Connect to the instance using SSH

Install and manage Nginx

Clone website source code from GitHub

Deploy static files to /var/www/html

Verify the website locally and through its public URL



5. Important Instructions
Use Ubuntu for this assignment. The supplied commands use the apt package manager.

Use Nginx as the web server.

Launch the instance in a public subnet with a route to an Internet Gateway.

Enable Auto-assign Public IP.

Allow SSH on port 22 from your IP address only.

Allow HTTP on port 80 from Anywhere-IPv4 (0.0.0.0/0).

Run the Linux commands on the EC2 instance after connecting through SSH.

Use the application repository below:
