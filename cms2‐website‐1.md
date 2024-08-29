# Vendor
    --https://github.com/DevvitIO/CMS2/tree/master

# Product
    --CMS2

# Environment acquisition mode
1. Environmental source address: https://github.com/DevvitIO/CMS2/tree/master
2. Build the website source code: the content of the website folder
3. CMS version: V 1.0
4. PHP version at the time of audit: 5.6.27
5. Database version during audit: 5.5.53
6. Dockerfile and source file download address: https://github.com/QiNg-y/cccvvveee/blob/main/docker-cms2.zip

# Description
The configuration file that connects the site to the database is not controlled. Therefore, attackers can remotely access the file and obtain the file content, resulting in information leakage.

# Analysis
The IP address, user name, and password of the database connection are written to config.ini, and the code obtains the required connection data by including this configuration file.
![image](https://github.com/user-attachments/assets/1a4b80b9-3da4-4317-8eb3-f35fa31d2628)
However, the configuration file is not controlled. Attackers can remotely access the file and obtain the file content, resulting in information leakage.

# POC
After the success of the web site set up, visit: http://ip:port/connections/config.ini
![image](https://github.com/user-attachments/assets/44e41b23-b8d9-4cd6-9307-b24628b8b9ae)




