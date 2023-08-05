Data location is /home/pi/mycar/data. All tub folders in this directory will be used to create your model. Remove anything you don't want included. 

Open a terminal window and run the upload_training_data_to_s3_bucket.py. The Python upload_training_data_to_s3_bucket.py will zip data folder including sub folders and upload the zip to AWS to create your model.

    python3.8 ~/upload_training_data_to_s3_bucket.py

The python code will return 
1. your mac address
1. your data zip file name **_mac_date_time.zip_**
1. your models zip file name - same as data zip
1. progress bar waiting for model to be completed. (This should be less than 15 min)
1. downloading message

Once this is completed, you will need to unzip the the new zip file that was downloaded into your Models folder.  

    cd ~/mycar/Models
    unzip mac_date_time.zip

There are two files in the models zip
1. Inference model - **_mac_date_time.h5_**
1. image of the training loss - **_mac_date_time.png_**



