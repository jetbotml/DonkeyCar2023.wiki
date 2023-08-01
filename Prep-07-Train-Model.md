### **TRAIN**

Use EC2 IP from event XXX.XXX.XXX.XXX

**login to server**

    ssh -i ~/dc2023atlp/DonkeyCar2023-08.pem ubuntu@3.91.50.29 ubuntu@XXX.XXX.XXX.XXX

**Clean out data and models folders if needed**

    sudo rm -r ~/mycar/data
    mkdir ~/mycar/data
    sudo rm -r ~/mycar/models
    mkdir ~/mycar/models

**get data from S3**

    aws s3 cp s3://AWSBucketName/zipname.zip ~/mycar
    cd ~/mycar
    unzip zipname.zip

**Build model**

    conda activate donkey
    python ~/mycar/manage.py train --tub ~/mycar/data/tub-folder-name --model ~/mycar/models/modelname.h5
    zip -r modelname.zip models
    aws s3 cp modelname.zip s3://AWSBucketName
    conda deactivate
