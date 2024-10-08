```markdown
# Deploying a React Project on AWS S3

This guide provides step-by-step instructions for deploying a React application on AWS S3 for static website hosting.

## Prerequisites

- AWS Account: Ensure you have an AWS account with access to the S3 service.
- AWS CLI Installed: Make sure the AWS Command Line Interface (CLI) is installed and configured.
- React Project: Have a React project ready for deployment.

## Steps to Deploy

### 1. Build Your React Project

Navigate to your React project directory in the terminal and run:


npm run build
```

This command creates a `build` directory containing the static files for your application.

### 2. Create an S3 Bucket


```bash
aws s3 mb s3://startup-aws-react-application --region us-east-1```

### 3. Configure the S3 Bucket for Static Website Hosting

Set up the S3 bucket for static website hosting with the following command:

```bash
aws s3 website s3://startup-aws-react-application/ --index-document index.html --error-document index.html
```

### 4. Upload React Build Files to S3

Upload the contents of the `build` directory to the S3 bucket using:

```bash
aws s3 sync build/ s3://startup-aws-react-application --acl public-read
```

### 5. Set Bucket Policy (If Required)

```bash
aws s3api put-bucket-policy --bucket startup-aws-react-application --policy '{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::startup-aws-react-application/*"
    }
  ]
}'
```

### 6. Access Your React App

You can access your deployed React application via the S3 website URL, which can be obtained using:

```bash
aws s3 website s3://startup-aws-react-application/
```

The URL will typically be in the format:

```
http://startup-aws-react-application.amazonaws.com
```

### 7. Optional: Set Up a Custom Domain

To use a custom domain for your application, configure your domain registrar or use Amazon Route 53 to point your domain to the S3 bucket.

### 8. YouTube Resources
```
https://www.youtube.com/watch?v=H-qjiZ_AGKg
```

### 9. Here are some screenshots from the deployment process:

<img width="1440" alt="Screenshot 2024-10-08 at 1 49 33 AM" src="https://github.com/user-attachments/assets/d3be55fa-18e9-41d5-81ac-dd790a7a7ada">
<img width="1440" alt="Screenshot 2024-10-08 at 1 50 17 AM" src="https://github.com/user-attachments/assets/830cc8d5-048e-4dfd-a06d-932352e251a5">
<img width="1440" alt="Screenshot 2024-10-08 at 1 50 33 AM" src="https://github.com/user-attachments/assets/6073fc6e-05f6-4b68-9f60-f3e9606c2453">
<img width="1440" alt="Screenshot 2024-10-08 at 1 50 48 AM" src="https://github.com/user-attachments/assets/fb2c2658-2436-465d-92e2-e515578c9358">
<img width="1440" alt="Screenshot 2024-10-08 at 1 51 07 AM" src="https://github.com/user-attachments/assets/a35bade9-9fd0-4916-9c2e-6533f671e536">
<img width="1440" alt="Screenshot 2024-10-08 at 1 54 23 AM" src="https://github.com/user-attachments/assets/dc683cac-443e-4042-9af0-ae66a40fee88">
<img width="1440" alt="Screenshot 2024-10-08 at 1 54 37 AM" src="https://github.com/user-attachments/assets/e58967fd-f218-4468-ae0e-a5ea9689ab9f">


### 10. Issues Faced
1. Bucket Name Already Exists
Issue: If you receive an error stating that the bucket name already exists, it means that the name you chose is already in use globally by another AWS user.

Solution: Try using a different, unique bucket name.

2. Permissions Error
Issue: You may encounter a permissions error when trying to upload files or access the website.

Solution: Ensure that your bucket policy is correctly set to allow public read access and that your AWS IAM user has sufficient permissions to perform S3 operations.

### 11. Special Issues

- [Special Issue 1.pdf](https://github.com/user-attachments/files/17291036/Special.Issue.1.pdf)

- [Special Issue 2.pdf](https://github.com/user-attachments/files/17290951/Special.Issue.2.pdf)


## Website Link
[Home Page](https://startup-aws-react-application.s3.amazonaws.com/Applications/index.html)
