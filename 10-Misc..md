
sudo apt install awscli

aws --version

python --version

history

history > CLIhistory.txt

**Installing the Chromium Browser on the Raspberry Pi**

sudo apt install chromium-browser -y

sudo apt-get install zip unzip -y

sudo piwiz


***
**Install Amazon SSM Agent:**

sudo curl https://s3.amazonaws.com/ec2-downloads-windows/SSMAgent/latest/debian_arm/amazon-ssm-agent.deb -o amazon-ssm-agent.deb

sudo dpkg -i amazon-ssm-agent.deb

**remove amazon-ssm-agent.deb once package is installed**

rm amazon-ssm-agent.deb

**Register your Raspberry Pi as a managed instance!**

sudo service amazon-ssm-agent stop

sudo amazon-ssm-agent -register -code "activation-code" -id "activation-id" -region "us-east-1"

**Replace activation-code and activation-id with the activation code and id you recorded earlier. Replace region with a region name, such as us-east-1.**

**Start amazon-ssm-agent again so it can communicate with AWS.**

sudo service amazon-ssm-agent start

**You may find yourself stuck in the logs that follow once you. run this command. Ctrl + C will get you out of this, and won't close your pi's connection to AWS.**





