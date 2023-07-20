Ubuntu


***


sudo apt install zip unzip -y

python3 -m pip install awscli

aws configure


***


aws s3 cp s3://sdfgsdgs/data.zip /home/ubuntu/mycar

unzip data.zip

donkey train --tub /home/ubuntu/mycar/data  --model /home/ubuntu/mycar/models/model.h5

zip -r models.zip models

aws s3 cp models.zip s3://

 



