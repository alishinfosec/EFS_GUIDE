**AWS EFS Shared Storage and Web Server Deployment**

**Objective**

This document outlines the step-by-step process for deploying a highly
available web service on Amazon Web Services (AWS) using two EC2
instances and a shared Amazon Elastic File System (EFS). This
configuration ensures that both web servers have access to the same
content, making it easy to manage and update website files centrally.

![How Amazon EFS works - Amazon Elastic File System](Ebs.png)


**Prerequisites**

- An active AWS account with the necessary permissions to create VPCs,
  EC2 instances, EFS file systems, and security groups.

- Familiarity with the AWS Management Console.

- An SSH client for connecting to the EC2 instances.

**End Goal**

Upon completion of this guide, you will have a working, highly available
web application architecture where:

- Two web servers are running on EC2 instances in separate Availability
  Zones for redundancy.

- Both web servers are using Ubuntu Server 20.04 LTS.

- All web content is served from a single, shared Amazon EFS file
  system.

- Network traffic is securely managed using dedicated security groups
  for web access and EFS communication.

**Step 1: Create a Virtual Private Cloud (VPC)**

First, we need to create a dedicated network for our resources.

1.  Go to the **VPC** service in the AWS Management Console.

2.  Click **\"Create VPC\"**.

3.  Choose **\"VPC and more\"**. This option automatically creates a
    VPC, subnets, and an internet gateway for you, which is perfect for
    this project.

4.  Give your VPC a name, like Shared-EFS-VPC, and leave the other
    settings as default.

5.  Click **\"Create VPC\"**.

This will give you a network environment with subnets in two different
Availability Zones.

**Step 2: Create Security Groups**

Now we\'ll create two security groups to control network traffic to our
resources.

**Security Group 1: Webserver-SG**

This group will be for our EC2 instances. It allows inbound traffic on
web ports.

1.  Go to the **EC2** service and select **\"Security Groups\"** from
    the left-hand menu.

2.  Click **\"Create security group\"**.

3.  Give it a name: Webserver-SG.

4.  Add a description: \"Allows HTTP and HTTPS traffic.\"

5.  Select your new VPC (Shared-EFS-VPC).

6.  Under **\"Inbound rules\"**, click **\"Add rule\"** and configure
    the following:

    - **Type:** HTTP (Port 80), **Source:** Anywhere-IPv4 (0.0.0.0/0).

    - **Type:** HTTPS (Port 443), **Source:** Anywhere-IPv4 (0.0.0.0/0).

    - **Type:** SSH (Port 22), **Source:** My IP (for remote access to
      your EC2 instances).

**Security Group 2: EFS-SG**

This group will be for the EFS mount targets. It\'s a key security
measure. It will only allow traffic from EC2 instances associated with
the Webserver-SG.

1.  Create another new security group.

2.  Give it a name: EFS-SG.

3.  Add a description: \"Allows NFS traffic from Webserver-SG.\"

4.  Select your new VPC.

5.  Under **\"Inbound rules\"**, click **\"Add rule\"** and configure
    the following:

    - **Type:** NFS (Port 2049).

    - **Source:** Start typing the name of your first security group
      (Webserver-SG). The ID of the security group will appear. Select
      it. This is a **crucial step** for locking down access.

**Step 3: Launch Two EC2 Instances**

We\'ll launch two EC2 instances in different subnets for high
availability.

1.  Go to the **EC2** dashboard and click **\"Launch instances\"**.

2.  **Name and tags:** Name the first instance Webserver-1.

3.  **Application and OS Images (AMI):** Choose an **Ubuntu Server 20.04
    LTS (HVM)** AMI.

4.  **Instance type:** t2.micro (free tier eligible).

5.  **Key pair (login):** Create a new key pair or choose an existing
    one.

6.  **Network settings:**

    - **VPC:** Select your new VPC (Shared-EFS-VPC).

    - **Subnet:** Choose one of the subnets (e.g., Public subnet 1).

    - **Firewall (security groups):** Select the **Webserver-SG** you
      just created.

7.  **Advanced details \> User data:** This script will install a web
    server and the EFS client for Ubuntu.

8.  #!/bin/bash

9.  sudo apt-get update -y

10. sudo apt-get install -y apache2

11. sudo systemctl start apache2

12. sudo systemctl enable apache2

13. sudo apt-get install -y amazon-efs-utils

14. Review and **\"Launch instance\"**.

15. Repeat the process for a second instance, Webserver-2, but this
    time, launch it in the **other subnet** (Public subnet 2).

**Step 4: Create the Amazon EFS File System**

This is our shared storage.

1.  Go to the **EFS** service and click **\"Create file system\"**.

2.  **VPC:** Select your new VPC (Shared-EFS-VPC).

3.  Click **\"Customize\"** and provide a name, like My-Web-EFS.

4.  Click **\"Next\"** until you get to the **\"Network access\"** page.

5.  For each subnet in your VPC, select its corresponding mount target
    and **replace the default security group with your EFS-SG**.

6.  Review and **\"Create\"**.

Once created, click on the file system and note its **\"DNS name\"** and
**\"File system ID\"**. You\'ll need this information for the next step.

**Step 5: Mount EFS to EC2 Instances**

Finally, we\'ll connect the two EC2 instances to the EFS file system.

1.  SSH into Webserver-1 using the key pair you created.

2.  Create a directory to mount the EFS to:

3.  sudo mkdir /var/www/html/efs

4.  Now, mount the EFS using the file system ID. You can find this ID in
    the EFS console.

5.  sudo mount -t efs -o tls,accesspoint=none fs-xxxxxxxx:/
    /var/www/html/efs

> (Replace fs-xxxxxxxx with your actual EFS ID)

6.  Now, let\'s create a test file on the EFS from the first web server:

7.  sudo sh -c \'echo \"This is Webserver 1\" \>
    /var/www/html/efs/test.html\'

8.  Repeat steps 1-4 for Webserver-2. The test.html file created on the
    first server should now be visible on the second one.

Now, navigate to the public IP of your EC2 instances in your browser,
appending /efs/test.html to the URL. Both web servers should display the
same file, demonstrating that they are successfully sharing the EFS!
