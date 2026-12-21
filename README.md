# aws-static-website-deployment
AWS project: Deploying and hosting a static portfolio website using Amazon S3.# AWS Static Website Deployment Using Amazon S3

## Project Overview

This project demonstrates how to deploy and host a static website using Amazon Web Services (AWS) S3.

The goal was to understand cloud storage, static website hosting, bucket permissions, and basic cloud security configurations.

## Project Objectives

- Create an Amazon S3 bucket.
- Upload website files to S3.
- Configure static website hosting.
- Understand S3 bucket permissions.
- Configure a bucket policy.
- Test website accessibilities.
- Understand public access and cloud security risks.

## AWS Services and Technologies Used

- Amazon S3
- AWS Management Console
- HTML
- CSS
- JSON
- GitHub

## Project Implementation

### 1. Created an S3 Bucket

Created an S3 bucket to store the static website files.

### 2. Uploaded Website Files

Uploaded the `index.html` file containing the website structure and styling.

The website includes:
- About Me
- Skills and Technologies
- Featured Projects
- Contact section

### 3. Enabled Static Website Hosting

Configured the S3 bucket to host a static website.

Hosting configuration:
- Hosting type: Host a static website
- Index document: `index.html`

### 4. Configured Bucket Permissions

Configured public access settings to allow visitors to access the website.

Added a bucket policy granting public read access to website objects.

Example bucket policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::s3-bucket-website0/*"
    }
  ]
}
```

### 5. Troubleshooting

During deployment, I encountered the following issues:

**403 Forbidden – Access Denied**

Cause: Public read access was not configured correctly.

Solution: Reviewed S3 Block Public Access settings and configured a bucket policy.

**404 Not Found – NoSuchKey**

Cause: The index document was incorrectly configured as `indext.html` instead of `index.html`.

Solution: Corrected the index document name and checked the missing error document configuration.

## Security Considerations

- Public read access should only be granted to files intended for public viewing.
- Never upload AWS access keys, passwords, or confidential information.
- Understand the risks of disabling S3 Block Public Access.
- Use least-privilege permissions wherever possible.
- Consider Amazon CloudFront with Origin Access Control for a more secure production deployment.

## Key Learning Outcomes

Through this project, I learned:

- How Amazon S3 stores objects.
- How to configure static website hosting.
- How to read and understand S3 bucket policies.
- The meaning of Principal, Effect, Action, and Resource in IAM policies.
- How public access settings affect website availability.
- How to troubleshoot 403 and 404 errors.

## Project Status

Deployment configuration completed. Final website accessibility testing is pending confirmation.

## Future Improvements

- Configure Amazon CloudFront.
- Add a custom domain.
- Enable HTTPS.
- Improve website content and design.
- Document additional AWS security projects.



## Project Screenshots

### Step 1: Amazon S3 Bucket

![S3 Bucket](screenshot/01-s3-bucket.png)

### Step 2: Static Website Hosting

![Static Website](screenshot/02-static-website.png)

### Step 3: Bucket Policy Configuration

![Bucket Policy](screenshot/03-bucket-policy.png)

### Step 4: Live Website

![Live Website](screenshot/04-live-website.png)

![Live Website](screenshot/05-live-website.png)

![Live Website](screenshot/06-live-website.png)

