# Overview

This is the deliverable stuff for my final project project in SYS-360: Cloud Admin and Deploy. Part 1 involves the creation of a LAMP stack in AWS Learner's Lab, and part 2 involves beefing that stack up with CloudWatch, CouldTrail and TLS for monitoring and other security purposes. Anything not specifically mentioned in the guide was probably left default!


## Part 1

### Networking

**Started by creating a new VPC**
   * Navigate to VPC by searching it in AWS Learner's Lab
   * Hit ``Create VPC``
   * Name the VPC "MaxFinal"
   * IPv4 CIDR of ``10.10.0.0/16``<br>

**Next create subnets**
   * From the VPC dashboard, navigate to "Subnets"
   * Select ``Create Subnet``
   * Select the recently created VPC
   * Name the first subnet "PublicFinal"
   * Select ``US East (N. Virginia)/us-east-1a`` as the availability zone
   * Add ``10.10.1.0/24`` into the "IPv4 subnet CIDR block"
   * Hit ``Create Subnet`` and do the process again, replacing the name for "PrivateFinal", the "IPv4 subnet CIDR block with ``10.10.2.0/24`` and place it in a different availability zone, I picked ``US East (N.Virginia)/us-east-1c``<br>

**Internet Gateway Creation**
   * From the VPC dashboard, select "internet gateways"
   * Hit ``Create internet gateway`` and name it ``FinalGateway``
   * From the Internet Gateway page, right click the newly created gateway and attach it to the "MaxFinal" VPC.<br>

**Route Tables**
   * From the VPC dashboard select "Route tables"
   * Create 2 new route tables: ``PrivateFinal`` and ``PublicFinal`` and attach them to the "MaxFinal" VPC
   * Next, select the respect route tables from the Route tables screen, click on the "Subnet associations" tab in the menu that appears on the bottom of the window, and edit the subnet associations, pairing public to public and private to private.<br>

**Elastic IPs, Enabling Internet and NAT**
   * From the route table menu, select "PublicFinal", and click on the "Routes" tab that appears in the menu on the bottom of the screen
   * Click on "Edit routes", and add a new route.
   * Select ``0.0.0.0/0``, ``Internet Gateway``, and the internet gateway that was created earlier in this guide, and then save changes.
   * For the Elastic IPs, navigate to the EC2 console, and select "Elastic IPs".
   * Select ``Allocate Elastic IP address`` and allocate 2 new Elastic IPs. Make sure they are properly tagged as ``WebElastic`` and ``JumpElastic``. Make sure the network border group is set properly.
   * Finally, for the NAT Gateway, from the VPC dashboard, select "NAT gateways" and create a new gateway.
   * Name it "FinalNAT", tie it to the "PublicFinal" subnet, and allocate a new Elastic IP to it.
   * Create the gateway.
   * Next, navigate to the route table menu, and select the routes table for "PrivateFinal". 
   * Add a new route with a destination of ``0.0.0.0/0``, and a target of "NAT Gateway", selecting the gateway we just made.<br>

**Security Groups**
   * Create new security groups from either the EC2 or VPC dashboards.
   * Create 3 security groups to the following specifications (make sure to set the VPC properly)
       * "JumpSG" that allows SSH from anywhere
       * "WebSG" that allows HTTP from anywhere, and SSH from anywhere
       * "sqlSG" that allows SSH from anywhere, and TCP/3306 from WebFinal (for now, revisit this step after starting instances and change the source to the IP of the JumpFinal)<br>

### Instances

This section details the creation and configuration of the EC2 instances needed for this assignment. To begin, move to the EC2 dashboard, and select instances.

**JumpFinal**
 * Host an instance with the following properties:
    * Name - JumpFinal
    * AMI - Amazon Linux 2, t2.micro
    * Key pair - max-ec2
    * Network Settings
        * VPC - MaxFinal
        * Subnet - PublicFinal
        * Select existing security group - JumpSG
            * Advanced Network Configuration
            * Primary IP - 10.10.1.10 <br>

**WebFinal**
 * Host an instance with the following properties:
 * Name - WebFinal
    * AMI - Amazon Linux 2, t2.micro
    * Key pair - max-ec2
    * Network Settings
        * VPC - MaxFinal
        * Subnet - PublicFinal
        * Select existing security group - WebSG
            * Advanced Network Configuration
            * Primary IP - 10.10.1.20 <br>

**sqlFinal**
 * Host an instance with the following properties:
 * Name - sqlFinal
    * AMI - Amazon Linux 2, t2.micro
    * Key pair - max-ec2
    * Network Settings
        * VPC - MaxFinal
        * Subnet - PriateFinal
        * Select existing security group - sqlSG
            * Advanced Network Configuration
            * Primary IP - 10.10.2.10 <br>

 * Make sure to update the ``sqlSG`` security group to source from the IP of ``JumpFinal`` <br>
 * Associate the Elastic IP, ``WebElastic``, to the WebFinal instance. Make sure to select the proper instance and private IP.
    * Perform the same set of actions with ``JumpElastic`` and the JumpFinal instance. <br>

### Configs
First, transfer your SSH key onto JumpFinal
* ``scp -i key.pem key.pem ec2-user@IP-ADDRESS:~/.ssh``
* Then, SSH into JumpFinal, and update the permissions of the key, ``chmod 600 ~/.ssh/key.pem``
* Using this key, SSH into sqlFinal <br>
Next, we'll be configuring the backend on sqlFinal (guide used for the rest of Part 1 - https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/hosting-wordpress.html)
* Run the following commands:
* ``sudo yum update``
* ``sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2``
* ``sudo yum install -y mariadb-server``
* Start and Enable mariadb (``systemctl ... mariadb``
* ``sudo mysql_secure_installation``
    * no current root password, press enter
    * set a new root password and input it twice
    * remove anonymous users
    * disallow root login remotely
    * remove test database
    * reload privileges table
* Log into mysql - ``mysql -u root -p`` and enter the password when prompted
* Make sure to record this information for later
* Create a user for Wordpress - ``CREATE USER 'wpuser'@'WebFinal-IPAddress' IDENTIFIED BY 'password';
* Create a database for Wordpress, and grant the requistate privileges to the previously created account
    * ``CREATE DATABASE wordpress;``
    * ``GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'WebFinal-IPAddress' IDENTIFIED BY 'password';``
    * ``FLUSH PRIVILEGES;`` <br>
Next, SSH onto WebFinal and run the following commands:
* ``sudo yum update``
* ``sudo yum install httpd``
* ``sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2``
* ``sudo systemctl start httpd`` & ``sudo systemctl enable httpd``<br>
* Install WordPress - ``wget https://wordpress.org/latest.tar.gz``
* Unzip the WordPress download - ''tar -xzvf latest.tar.gz''
* Create the config file by duplicating the sample. Leave the sample as a backup - ``cp wp-config-sample.php wp-config.php``
* Edit the config file and fill the necessary information for the name, user, password and host (determined earlier in this process)
* Use this website to generate authkeys and salts, and paste them into the requisate parts of the config file: https://api.wordpress.org/secret-key/1.1/salt/
* Copy Wordpress to the webroot directory - ``sudo cp -r wordpress/* /var/www/html/``
* edit ``/etc/httpd/conf/httpd.conf`` to change ``AllowOverride None`` to ``AllowOverride All``
``` 
    Options Indexes FollowSymLinks
    #
    # AllowOverride controls what directives may be placed in .htaccess files.
    # It can be "All", "None", or any combination of the keywords:
    #   Options FileInfo AuthConfig Limit
    #
    AllowOverride None
```
* Install php-gd - ``sudo yum install php-gd``
* Update the ownership of the var/www directory like follows:
   * ``sudo chown -R apache /var/www``
   * ``sudo chgrp -R apache /var/www``
   * ``sudo chmod 2775 /var/www``
   * ``find /var/www -type d -exec sudo chmod 2775 {} \;``
   * ``find /var/www -type f -exec sudo chmod 0644 {} \;``
* Restart httpd
* Enabled mariadb on launch - ``sudo systemctl enable mariadb``
* Browse to WebFinal's IP Address via HTTP and complete the setup
![image](https://github.com/mbraylyan/SYS-360/assets/71139353/9eb50975-1b25-4c15-89b6-c680eabf21e5)

## Part 2
This section details the setup of CloudWatch and CloudTrail.

### CloudWatch
* Navigate to EC2, and enable detailed monitoring on sqlFinal and WebFinal by selecting each box, navigating to the actions menu, and enabling detailed monitoring
* Then, navigate to ``CloudWatch`` > ``All metrics`` and enable alarm recommendations. From there, create 3 alarms from resources available with recommendations, the defaults should generally be fine.
### CloudTrail
* Navigate to CouldTrail.
* Create a new trail named TrailFinal
* Create a new S3 bucket
* Disable SSE-KMS
* Enable Insight Events
* Create the Trail.
* Navigate to the S3 Bucket that was just made, and wait a bit for logs to accumulate.