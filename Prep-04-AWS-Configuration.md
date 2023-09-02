### S3 bucket

Create S3 bucket from the Amazon S3 Service
1. Select Create bucket 
1. Bucket name: (must be unique - see rules for bucket naming) your initials + date + donkeycar. (all lowercase, numbers, no spaces) 
1. keep defaults - select Create bucket button

### IAM Role for S3 upload/download

Create a Role with permissions to upload and download files from an S3 bucket. 

AWS IAM 
1. Select User
1. Select Create User. User name: **name**, then select Next
1. Permissions options: Select Attach polices directly
1. Permissions policies: add policy
1. Add Access Key: Command Line Interface (CLI)
1. Download access key and secret

> `{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "s3:ListAllMyBuckets",
            "Resource": "*"
        },
        {
            "Effect": "Allow",
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::XXXXXXXXXXXXXXXX"
        },
        {
            "Effect": "Allow",
            "Action": [
                "s3:PutObject",
                "s3:GetObject",
                "s3:DeleteObject"
            ],
            "Resource": "arn:aws:s3:::XXXXXXXXXXXXXXXXXX/*"
        }
    ]
}`


### Key Pair for EC2 login