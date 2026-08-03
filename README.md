<h1 align="center">
WordPress Web Solution on AWS
</h1>

<p align="center">
Production-style deployment of WordPress using AWS EC2, Apache, PHP-FPM, MySQL, Linux LVM and Amazon EBS.
</p>


# Project Overview

This project demonstrates the deployment of a production-style WordPress application on Amazon Web Services (AWS) using a two-tier architecture consisting of:

- A dedicated Web Server running Apache, PHP-FPM, and WordPress
- A dedicated Database Server running MySQL 8.4

To improve storage flexibility and scalability, Linux Logical Volume Manager (LVM) was configured using multiple Elastic Block Store (EBS) volumes attached to each EC2 instance.

The project simulates a real-world deployment where the application layer and database layer are isolated on separate servers.


# WordPress Deployment on AWS Using Separate Web and Database Servers

![AWS](https://img.shields.io/badge/AWS-EC2-orange)
![Linux](https://img.shields.io/badge/Linux-RHEL-red)
![Apache](https://img.shields.io/badge/Web_Server-Apache-blue)
![PHP](https://img.shields.io/badge/PHP-8.3-purple)
![MySQL](https://img.shields.io/badge/Database-MySQL_8.4-blue)
![LVM](https://img.shields.io/badge/Storage-LVM-success)

---



# Project Objectives

The objectives of this project were to:

- Deploy WordPress on AWS EC2
- Configure Apache and PHP-FPM
- Configure MySQL on a dedicated database server
- Connect WordPress to a remote MySQL database
- Implement Linux Logical Volume Manager (LVM)
- Configure persistent storage using EBS volumes
- Practice Linux system administration
- Understand client-server architecture

---


# Technologies Used

| Technology | Purpose |
|------------|---------|
| AWS EC2 | Virtual Machines |
| AWS EBS | Block Storage |
| RHEL 10 | Operating System |
| Apache HTTP Server | Web Server |
| PHP 8.3 | Server-side Scripting |
| PHP-FPM | FastCGI Process Manager |
| MySQL 8.4 | Database |
| WordPress | Content Management System |
| Linux LVM | Storage Management |

---

# Step 1- Preparing Web Server

1.  Launching an EC2 instance that will server as "web Server" 

![web server](<Images/1- web server.png>)

![web server](<Images/2- web server.png>)

2.  Create 3 Elastic Block Storage (EBS) and attach it to the web server EC2

![ebs](<Images/3- ebs volume.png>)

![ebs](<Images/4- attach volume.png>)

![ebs](<Images/5- all volume attached.png>)


3.  Login into the EC2 via the linux terminal

```
ssh -i "key.pem" ec2-user@web-server-public-ip
```

![ssh](<Images/6- ec2 login.png>)

4.  Check that block are attached to the web server

```
lsblk
```
   
![block](<Images/7- block attached.png>)

5.  Check all mounted disk and free space on the web server

```
df -h
```

![df-h](<Images/8- check mounted disk.png>)

6.  Create a single partition on each of the 3 disks attached to the server
> /dev/nvme1n1

>/dev/nvme2n1

>/dev/nvme3n1

```
sudo gdisk /dev/nvme1n1
```

![gdisk](<Images/9- g-disk.png>)

The gdisk command refuse to work due to the version of the RHEL i used. The gdisk command has been removed on the newer version of RHEL, so i had to use the fdisk command

```
sudo fdisk /dev/nvme1n1
sudo fdisk /dev/nvme2n1
sudo fdisk /dev/nvme3n1
```

![fdisk1](<Images/10- fdisk 1.png>)
![fdisk2](<Images/11- fdisk 2.png>)
![fdisk3](<Images/12- fdisk 3.png>)

7.  Check all newly configured partition volumes

```
lsblk
```

![lsblk](<Images/13- new bll.png>)

8.  Install the Logical Volume Manager (LVM)

```
sudo yum install lvm2 -y
```
![lvm](<Images/14-install lvm.png>)

9.  Check available partitions

```
sudo lvmdiskscan
```

![diskscan](Images/15-partitions.png)

10. Create Physical Volumes (PV) on each of the 3 newly created partitions and verify the Physical volumes has been created successfully.

```
sudo pvcreate /dev/nvme1n1p1 /dev/nvme2n1p1 /dev/nvme3n1p1

sudo pvs
```

![pv](<Images/16-create pv.png>)


11. Add all 3 PVs to a volume group and verify that the VG has been created successfully

```
sudo vgcreate webdata-vg /dev/nvme1n1p1 /dev/nvme2n1p1 /dev/nvme3n1p1

sudo vgs
```

![vg](Images/17-vg.png)

12. Create 2 logical volumes (LV) from the volume group. Name it **"apps-lv"** and **"logs-lv"** and verify that the LV has been created successfully.

```
sudo lvcreate -L 14G -n apps-lv webdata-vg

sudo lvcreate -L 14G -n logs-lv webdata-vg

sudo lvs
```

![lv](Images/18-lvm.png)


13. Verify the entire setup

```
sudo vgdisplay -v #view complete setup -VG. PV, and LV
```
![setup](<Images/19-entire setup.png>)


14. list all blocks

```
lsblk
```

![lsblk](Images/20-list.png)

15. Format the logical volumes with the ext4 filesystem and verify that the LV has been formatted successfully.

```
sudo mkfs.ext4 /dev/webdata-vg/apps-lv

sudo mkfs.ext4 /dev/webdata-vg/logs-lv
```

![format](<Images/21-format LV.png>)

16. Create **/var/www/html** directory to store website files and **/home/recovery/logs** to store backup file of the log data

```
sudo mkdir -p /var/www/html

sudo mkdir -p /home/recovery/logs
```

17. Mount **/var/wwww/html** on **apps-lv**

```
sudo mount /dev/webdata-vg/apps-lv /var/www/html
```

![apps-lv](<Images/22- mount apps-lv.png>)


18. backup all the files in the log directory **/var/log** into **/home/recovery/logs** before mounting the logs-lv file system

```
sudo rsync -av /var/log /home/recovery/logs
```
![logs](<Images/23-backup log.png>)

19. Mount **/var/log** on **logs-lv** logical volume 
20. Restore log file back into **/var/log** directory

```
sudo mount /dev/webdata-vg/logs-lv /var/log

sudo rsync -av /home/recovery/logs/log/ /var/log
```

![logs](<Images/24- mount and restore log.png>)

21. Update **/etc/fstab** file to ensure that the mounted configuration persists after the restart of the server.

Get the UUID of the device and Update the /etc/fstab file with the format shown inside the file using the UUID. 
```
sudo blkid

sudo vi /etc/fstab
```

![fstab](Images/25-etc.fstac.png)

22. Test the configuration and reload the daemon

```
sudo mount -a  

sudo systemctl daemon-reload
```

![mount](Images/26-configuration.png)



# Step 2- Preparing the Database Server

1.  Launching an EC2 instance that will server as "Database Server" 

![dbserver](<Images/27- database server instance.png>)

2.  Create 3 Elastic Block Storage (EBS) and attch it to the Database server EC2

![db volume](<Images/28- db volume.png>)


3.  Login into the EC2 via the linux terminal

```
ssh -i "key.pem" ec2-user@web-server-public-ip
```

![ssh](<Images/29-ssh db server.png>)

4.  Check that block are attached to the database server
   

5.  Check all mounted disk and free space on the web server

```
lsblk

df -h
```
![lsblk](<Images/30-lsblk &df.png>)
   


6.  Create a single partition on each of the 3 disks attached to the Database server

```
sudo fdisk /dev/nvme1n1
sudo fdisk /dev/nvme2n1
sudo fdisk /dev/nvme3n1
```

![fd](<Images/31- fdisk partition 1.png>)
![fd](<Images/32- fdisk partition 2.png>)
![fd](<Images/33- fdisk partition 3.png>)


7.  Check all newly configured partition volumes

```
lsblk
```

![lsblk](Images/34-lsblk.png)

8.  Install the Logical Volume Manager (LVM)

```
sudo yum install lvm2 -y
```
![lvm](<Images/35-LVM install.png>)

9.  Check available partitions

```
sudo lvmdiskscan
```

![scan](<Images/36-LVM diskscan.png>)

10.  Create Physical Volumes (PV) on each of the 3 newly created partitions and verify the Physical volumes has been created successfully.

```
sudo pvcreate /dev/nvme1n1p1 /dev/nvme2n1p1 /dev/nvme3n1p1

sudo pvs
```

![pvs](<Images/37 -pv.png>)


11.  Add all 3 PVs to a volume group and verify that the VG has been created successfully

```
sudo vgcreate database-vg /dev/nvme1n1p1 /dev/nvme2n1p1 /dev/nvme3n1p1

sudo vgs
```

![vgs](<Images/38 -VGS.png>)

12.  Create 2 logical volumes (LV) from the volume group. Name it **"db-lv"** and **"logs-lv"** and verify that the LV has been created successfully.

```
sudo lvcreate -L 14G -n db-lv database-vg

sudo lvcreate -L 14G -n logs-lv database-vg

sudo lvs
```

![lvs](Images/39-LV.png)



13.   list all blocks

```
lsblk
```

![lsblk](<Images/40-verify setup.png>)

14.  Format the logical volumes with the ext4 filesystem and verify that the LV has been formatted successfully.

```
sudo mkfs.ext4 /dev/database-vg/db-lv

sudo mkfs.ext4 /dev/database-vg/logs-lv
```
![format](Images/41-format.png)


15.  Create **/db** directory to store data and **/home/recovery/logs** to store backup file of the log data

16. Mount **/var/www/html** on **db-lv**

17. backup all the files in the log directory **/var/log** into **/home/recovery/logs** before mounting the logs-lv file system

```
sudo mkdir -p /db

sudo mkdir -p /home/recovery/logs

sudo mount /dev/database-vg/db-lv /db

sudo rsync -av /var/log /home/recovery/logs
```


![db](<Images/42 - mount db-lv.png>)


18. Mount **/var/log** on **logs-lv** logical volume 

19. Restore log file back into **/var/log** directory

```
sudo mount /dev/webdata-vg/logs-lv /var/log

sudo rsync -av /home/recovery/logs/log/ /var/log
```

![log](<Images/43- mount log-lv.png>)

20.  Update **/etc/fstab** file to ensure that the mounted configuration persists after the restart of the server.

Get the UUID of the device and Update the /etc/fstab file with the format shown inside the file using the UUID. 
```
sudo blkid

sudo vi /etc/fstab
```

![fstab](<Images/44- fstab database.png>)

21.  Test the configuration and reload the daemon

```
sudo mount -a  

sudo systemctl daemon-reload
```

![conf](<Images/45- databse conf.png>)

    
# Step 3- Install WordPress on the Web Server EC2

1.  Update the web server

```
sudo yum -y update 
```

![server update](<Images/46-server update.png>)

2.  Install wget, Apache and it's dependencies

```
sudo yum wget httpd php-fpm php-json
```

![apache](<Images/47- apache .png>)


3.  Start and enable Apache

```
sudo systemctl enable httpd
sudo systemctl start httpd
```

![apache](<Images/48-enable apache.png>)

4.  Install PHP and its dependencies

```
sudo yum install php php-fpm php-mysqlnd php-gd php-json php-opcache php-curl -y
```

![php](<Images/49-php .png>)
![php](<Images/49-php dependecies.png>)

5.  Verify php version

```
php -v
```

![php version](<Images/50-php version.png>)


6.  Verify Php running

![alt text](<Images/51-php running.png>)


7.  Configure SELinux policies
   
```
sudo setsebool -P httpd_can_network_connect_db 1
sudo chown -R apache:apache /var/www/html
sudo chcon -t httpd_sys_rw_content_t /var/www/html -R
```

![SELinux](Images/53-selinux.png)


8.  Download Wordpress
-   create wordpress directory and switch to wordpress directory
-   Download wordpress and copy wordpress content to /var/www/html
-   Extract wordpress
```
mkdir wordpress

cd wordpress

wget https://wordpress.org/latest.tar.gz

sudo tar xzvf latest.tar.gz   
```

![wordpress](<Images/54 wordpress.png>)


9.  Test to see the default Apache page on a browser using the public IP address

![redhat](<Images/55 redhat test page.png>)


# Step 4- Install MySQL on the Database Server EC2

1.  Update the database server

```
sudo yum -y update 
```

![server](<Images/56 - server update.png>)

2.  Install Mysql

```
sudo yum install mysql-server -y
```

![mysql](<Images/57- mysql.png>)

MySQL was not install due to the version for the RHEL. The command was later changed to work for the latest version of RHEL.

```
sudo dnf install mysql8.4-server -y
```
![mysql](<Images/58-mysql install.png>)

3.   Verify that MySQL service is up and running

```
sudo systemctl enable mysqld
sudo systemctl start mysqld
```

![mysql](<Images/59. mysql running.png>)


# Step 5- Configure DB to work with wordpress

1.  Create database on mysql
   -    create new user on the database 
   -    Grant all priviledges of the database to the user
   -    flush priviledges
   -    show databases



```
CREATE DATABASE wordpress;

CREATE USER 'myuser'@'172.31.x.x' IDENTIFIED BY '********';

GRANT ALL PRIVILEGES ON wordpress.* TO 'myuser'@'172.31.x.x';

FLUSH PRIVILEGES;

SHOW DATABASES;
```


![mysql](<Images/60-mysql user.png>)


# Step 6- Configure WordPress to connect to remote database

1.  Open MySQL port 3306 on the DB Server EC2. Access to the DB Server is allowed only from the Web Server IP address. In the inbound rule, /32 is configured as source.

![sec](Images/61-secgroup.png)

2.  Remote Database Connection

Connect to the Database Server through the web server using the MySQL client.

```bash
mysql -u myuser -p -h DATABASE_PRIVATE_IP
```

![mysql](<Images/62-connect mysql from webserver.png>)


Successful connection confirmed that:

- Security Groups were correctly configured
- MySQL accepted remote connections
- User permissions were correctly assigned
- can successfully execute command from the web server



3.  Access the webserver from the browser with the wordpress and public ip

```
http://WEB_SERVER_PUBLIC_IP/wordpress
```
![webs](<Images/63- conecting from web.png>)

There was an error due to the PHP configuration file (wp-config.php) that has not been updated.


The `wp-config.php` file was updated with:

```php
define('DB_NAME','wordpress');
define('DB_USER','myuser');
define('DB_PASSWORD','********');
define('DB_HOST','DATABASE_PRIVATE_IP');
```

![php](<Images/64-php config file.png>)

4. Access the web page again with the Web Server public IP address and install wordpress on the browser

![wp](<Images/wordpress page.png>)

![wp](<Images/wordpress page2.png>)
![wp](<Images/wordpress page3.png>)
![wp](<Images/wordpress page4.png>)





---

# Troubleshooting

| Problem | Resolution |
|----------|------------|
| MySQL package not found | Installed `mysql8.4-server` instead of `mysql-server` |
| Remote connection timed out | Opened port 3306 in Security Group |
| WordPress couldn't connect to database | Corrected database credentials in `wp-config.php` |
| HTTP 500 Error | Fixed syntax error in `wp-config.php` |
| PHP modules missing | Installed required PHP extensions |

---

# Skills Demonstrated

- Amazon EC2
- Elastic Block Store (EBS)
- Linux Administration
- Logical Volume Management (LVM)
- Apache HTTP Server
- PHP-FPM
- MySQL Administration
- WordPress Deployment
- Client-Server Architecture
- Networking
- Security Groups
- Remote Database Configuration
- Linux File Permissions
- Systemd Service Management
- Troubleshooting

---

# Lessons Learned

This project provided hands-on experience in deploying a production-style web application using AWS infrastructure.

Key lessons include:

- Configuring scalable Linux storage using LVM
- Separating application and database layers
- Managing Apache and PHP services
- Configuring secure remote MySQL access
- Troubleshooting web server and database connectivity issues
- Deploying and configuring WordPress in a Linux environment

---
# Conclusion
This project demonstrates the deployment of a production-style WordPress application on AWS using a two-tier architecture. By separating the web and database layers, implementing Linux Logical Volume Manager (LVM), and configuring secure remote database access, I gained practical experience with Linux administration, AWS infrastructure, networking, and troubleshooting. The project also highlighted the importance of adapting deployment procedures to newer platform versions such as RHEL 10.

