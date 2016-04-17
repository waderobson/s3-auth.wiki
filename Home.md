# Intro
S3-Auth allows munki clients to connect securely, and directly to a munki repo hosted in [S3](https://aws.amazon.com/s3).

# Overview
Munki has a feature which enables Mac administrators to use middleware to change munki's HTTP request. S3-Auth uses this feature to create the HTTP headers necessary to authenticate to S3. The [Canonical URI](http://docs.aws.amazon.com/AmazonS3/latest/API/sig-v4-header-based-auth.html) is used to create a unique signature for each requested file/resource. The signature provides access to _only_ that resource for a 15 minute window.

## Why?
You might be asking yourself why? Why do I need this? I can think of 3 good reasons:  

1. Cost:
    * You only pay for what you use, when you use it.
    * There are no instances to keep running.
    * You can leverage amazons SSL certificate.
2. Security:
    * Signatures are created for each file downloaded.
    * Support SSL connections.
    * No system patching.
3. Scale: 
    * Load is no longer an issue.
    * Space is no longer an issue.


##Getting Started
What you need:  
* An AWS account
* A s3 bucket
* IAM user with limited policy
* Developement build of munki version 2.6.1.2721 or higher to use middleware. You can find that [here](https://munkibuilds.org/)


###Installing

######Step 1:  
Copy `middleware_s3.py` into `/usr/local/munki/`  
```!#bash
sudo curl https://raw.githubusercontent.com/waderobson/s3-auth/master/middleware_s3.py -o /usr/local/munki/middleware_s3.py
```
######Step 3:  
Setup your s3-auth preferences.  
```!#bash
sudo defaults write /Library/Preferences/com.github.waderobson.s3-auth AccessKey 'AKIAIX2QPWZ7EXAMPLE'
sudo defaults write /Library/Preferences/com.github.waderobson.s3-auth SecretKey 'z5MFJCcEyYBmh2BxbrlZBWNJ4izEXAMPLE'
sudo defaults write /Library/Preferences/com.github.waderobson.s3-auth Region 'us-west-2'
```
######Step 4:
Change your repo to point to your s3 bucket.  
```!#bash
sudo defaults write /Library/Preferences/ManagedInstalls SoftwareRepoURL  "https://S3_BUCKET_GOES_HERE.s3.amazonaws.com"
```