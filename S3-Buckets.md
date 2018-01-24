### Creating
Creating an S3 bucket is pretty straight forward. Here's the steps;

1. Login to your [S3 Console](https://console.aws.amazon.com/s3/home)
2. Select **Create Bucket**
3. Give the bucket a name. This name is unique to your bucket across all regions.
4. Chose the region that makes sense for you. Keeping in mind the pricing varies by regions - see [pricing](https://aws.amazon.com/s3/pricing/)

### Uploading
There are many ways to get your files uploaded, one of the easiest ways is going to be using [amazons cli tool](https://aws.amazon.com/cli/)

Once [installed](http://docs.aws.amazon.com/cli/latest/userguide/installing.html) you'll need to setup the credentials from your [read write account](Creating-Read-Write-Users).
```bash
aws configure
```

Once configured you'll be able to upload your Munki repo with this command. If you've used rsync before this should look familiar

```bash
aws s3 sync /path/to/munki/ s3://<S3_BUCKET_GOES_HERE>/ --exclude "*.git/*" --exclude "*.DS_Store*" --delete
```
