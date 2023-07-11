
aws --version

python --version

history > CLIhistory.txt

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



***
Get mac address to create unique S3 bucket name 

import uuid
import boto3
import numpy as np
import pandas as pd
from io import StringIO, BytesIO

s3 = boto3.client("s3")
s3_resource = boto3.resource('s3')

mac_address = uuid.getnode()
mac_address_hex = ':'.join(['{:02x}'.format((mac_address >> elements) & 0xff) for elements in range(0,8*6,8)][::-1])
print(mac_address_hex)

S3_mac_address = mac_address_hex.replace(":", "")
print(S3_mac_address)

print("S3 Bucket List")
response = s3.list_buckets()
for bucket in response['Buckets']:
    print(bucket['Name'])



