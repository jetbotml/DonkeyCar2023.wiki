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

***

### **TRAIN**


**Clean out data and models**

sudo rm -r ~/mycar/data

mkdir ~/mycar/data

sudo rm -r ~/mycar/models

mkdir ~/mycar/models

**Build model**

conda activate donkey

cd ~/mycar

aws s3 cp s3://AWSBucketName/data-date.zip ~/mycar

unzip data-date.zip

python ~/mycar/manage.py train --tub ~/mycar/data/tub-folder-name --model ~/mycar/models/model-date.h5

zip -r model-date.zip models

aws s3 cp model-date.zip s3://AWSBucketName
 
conda deactivate


 



