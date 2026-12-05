# Static Website Hosting on Amazon S3

A hands-on AWS project where I hosted a static website using Amazon S3, configured public access with a bucket policy, and verified it was live.

## Overview
- **Goal:** Host a simple HTML page using S3 static website hosting
- **Region:** us-east-1 (N. Virginia)
- **Services used:** Amazon S3, AWS CloudShell
- **Date:** 5 December 2026

## Steps
1. Created an S3 bucket (lowercase, globally unique name)
2. Turned off "Block all public access" for the bucket
3. Enabled **Static website hosting** with `index.html` as the index document
4. Added a bucket policy allowing public read access to objects
5. Uploaded `index.html`
6. Tested the website endpoint

## Bucket policy used
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicRead",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
    }
  ]
}
```
The `/*` at the end applies the rule to every object in the bucket.

## Troubleshooting
- **Problem:** Opening the website endpoint in my browser redirected to my router's login page instead of loading the site.
- **Cause:** S3 website endpoints only support HTTP (not HTTPS), and my network intercepted the request.
- **Fix:** I tested from AWS CloudShell using `curl`, which returned my page's HTML and confirmed the site was working.
- **Also learned:** A policy pasted into the wrong box (redirection rules instead of bucket policy) causes errors. Bucket policies belong under **Permissions**.

<img width="3024" height="2370" alt="IMG_7852" src="https://github.com/user-attachments/assets/3dacb78d-054b-4597-85e4-5ec214936007" />
<img width="3024" height="2662" alt="IMG_7869" src="https://github.com/user-attachments/assets/e2dabe87-e44c-4671-be41-600581708c2c" />
<img width="4032" height="3024" alt="IMG_7870" src="https://github.com/user-attachments/assets/8a747597-eff6-4a83-af81-c7d4207668b5" />

## Key takeaways
- S3 website endpoints serve HTTP only. HTTPS requires **CloudFront** with a certificate from **AWS Certificate Manager**.
- Public access needs two things: Block Public Access turned off, and a bucket policy that allows it.
- Always clean up (empty and delete the bucket) after labs to avoid charges.

## Next steps
- Add CloudFront for HTTPS and faster delivery
- Keep the bucket private using Origin Access Control
- Add a custom domain with Route 53

## Author
Nonhlanhla Octavia Jili
BA student, University of Johannesburg | Working towards AWS certifications
