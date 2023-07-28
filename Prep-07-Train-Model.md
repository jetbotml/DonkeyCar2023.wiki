### **TRAIN**

**login to server**

    ssh -i keyname.pem ubuntu@XXX.XXX.XXX.XXX

**Clean out data and models folders if needed**

    sudo rm -r ~/mycar/data
    mkdir ~/mycar/data
    sudo rm -r ~/mycar/models
    mkdir ~/mycar/models

**get data from S3**

    aws s3 cp s3://AWSBucketName/data-date.zip ~/mycar
    cd ~/mycar
    unzip data-date.zip

**Build model**

    conda activate donkey
    python ~/mycar/manage.py train --tub ~/mycar/data/tub-folder-name --model ~/mycar/models/model-date.h5
    zip -r model-date.zip models
    aws s3 cp model-date.zip s3://AWSBucketName
    conda deactivate
