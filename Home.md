Create Security Group for R Server

Launch EC2 Instance
 
Select Instance Type
 
Configure Instance Details
 
Add Tags
 
Configure Security Group
 
Review Instance Launch
 
Select a Key Pair
 
Review Instance Status
 
Note the Public DNS and connect SSH
 


Run following script:
sudo -s
cd
yum -y update
yum install wget
sudo yum install R -y
sudo yum groupinstall "Development Tools" -y
sudo wget https://download2.rstudio.org/rstudio-server-rhel-1.1.383-x86_64.rpm
sudo yum install --nogpgcheck rstudio-server-rhel-1.1.383-x86_64.rpm -y
useradd ruser
echo ruser:rpassword | chpasswd

go to http://ec2-54-229-245-241.eu-west-1.compute.amazonaws.com:8787 and sign in
 

Enjoy R
 


#!/bin/bash
#install R
yum install -y R

#install RStudio-Server 1.0.153 (2017-07-20)
wget https://download2.rstudio.org/rstudio-server-rhel-1.1.383-x86_64.rpm
sudo yum install --nogpgcheck rstudio-server-rhel-1.1.383-x86_64.rpm
#install shiny and shiny-server (2017-08-25)
R -e "install.packages('shiny', repos='http://cran.rstudio.com/')"
wget https://download3.rstudio.org/centos5.9/x86_64/shiny-server-1.5.4.869-rh5-x86_64.rpm
yum install -y --nogpgcheck shiny-server-1.5.4.869-rh5-x86_64.rpm
rm shiny-server-1.5.4.869-rh5-x86_64.rpm

#add user(s)
useradd ruser
echo ruser:rpassword | chpasswd
