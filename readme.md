# AWS Project 02 - Launch an EC2 Instance and Host a Static Website using Amazon S3

## Project Overview

This project was completed as part of my AWS and DevOps learning journey. The objective was to gain hands-on experience with core AWS services by launching an EC2 instance and hosting a static website using Amazon S3.

The website itself is hosted using Amazon S3 Static Website Hosting, while Amazon EC2 was launched to understand instance creation, networking, and security group configuration.

---

## AWS Services Used

- Amazon EC2
- Amazon S3
- Security Groups
- S3 Static Website Hosting
- Bucket Policy

---

## Project Architecture

```
                AWS Cloud

        +----------------------+
        |    Amazon EC2        |
        |   Amazon Linux 2023  |
        +----------------------+
                  |
                  | Learning EC2
                  |
        +----------------------+
        |     Amazon S3        |
        | Static Website       |
        | Hosting Enabled      |
        +----------------------+
                  |
                  |
          S3 Website Endpoint
                  |
                  |
               End Users
```

---

## Project Tasks

### EC2

- Launched an Amazon EC2 instance.
- Selected Amazon Linux 2023 AMI.
- Configured a Security Group.
- Allowed SSH (Port 22).
- Allowed HTTP (Port 80).
- Connected to the EC2 instance.

### S3

- Created an Amazon S3 bucket.
- Uploaded `index.html` and `style.css`.
- Enabled Static Website Hosting.
- Configured the index document.
- Applied a Bucket Policy for public read access.
- Verified the website using the S3 Website Endpoint.

---

## Project Structure

```
.
├── index.html
├── style.css
├── README.md
└── screenshots/
```

---

## Website Endpoint

```
http://my-static-website-s3-2026-kd.s3-website.ap-south-1.amazonaws.com/
```

---

## Key Learning

Through this project, I learned:

- How to launch and configure an Amazon EC2 instance.
- The purpose of Security Groups.
- How Amazon S3 stores objects.
- How Static Website Hosting works.
- The difference between an Object URL and an S3 Website Endpoint.
- How Bucket Policies are used to provide public access.
- How multiple AWS services can be used together in a simple cloud project.

---

## Future Improvements

- Configure CloudFront for faster content delivery.
- Register a custom domain using Route 53.
- Enable HTTPS using AWS Certificate Manager (ACM).
- Automate deployment using GitHub Actions.
- Provision infrastructure using Terraform.

---

## Author

**Kaushal Dagur**

Currently learning AWS, Linux, Git, Docker, Bash Scripting and DevOps by building hands-on projects.