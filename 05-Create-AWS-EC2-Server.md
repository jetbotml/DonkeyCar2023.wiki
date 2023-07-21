Canonical, Ubuntu, 22.04 LTS, amd64 jammy image build on 2023-05-16

Software Image (AMI)
Canonical, Ubuntu, 22.04 LTS, amd64 jammy image build on 2023-05-16
ami-053b0d53c279acc90
 
Virtual server type (instance type)
c6i.xlarge
 
Firewall (security group)
New security group
 
Storage (volumes)
1 volume(s) - 100 GiB (gp3)
 

***
**login to server**

ssh -i keyname.pem ubuntu@XXX.XXX.XXX.XXX

sudo apt install zip unzip -y

curl " https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip" unzip awscliv2.zip sudo ./aws/install

aws configure

