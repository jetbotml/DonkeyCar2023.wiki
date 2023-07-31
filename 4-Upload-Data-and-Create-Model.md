zip data folder and upload to AWS S3

Identify the folder (tub) you want to upload.

    zip -r data_zip_name.zip folder_to_zip
    aws s3 cp data_zip_name.zip s3://AWSBucketName