# Overview
S3-Auth allows mac clients a way to securely access your munki repo using amazons AWS4 rest api. 

## Why?
You might be asking yourself why? Why do I need this? I can think of 3 good reasons:  

1. Cost: You only pay for what you use, when you use it. There are no instances to keep running. You can leverage amazons SSL certificate.
2. Security: Signatures are created for each file downloaded. SSL connections are possible. No system patching.
3. Scale: Load is no longer an issue. Space is no longer an issue.


