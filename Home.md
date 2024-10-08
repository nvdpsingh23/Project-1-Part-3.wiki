```markdown
# Deploying a React Project on AWS S3

This guide provides step-by-step instructions for deploying a React application on AWS S3 for static website hosting.

## Prerequisites

- **AWS Account:** Ensure you have an AWS account with access to the S3 service.
- **AWS CLI Installed:** Make sure the AWS Command Line Interface (CLI) is installed and configured.
- **React Project:** Have a React project ready for deployment.

## Steps to Deploy

### 1. Build Your React Project

Navigate to your React project directory in the terminal and run:

```bash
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
