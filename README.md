# AWS EC2 Web Server Deployment using Terraform

## 1. Project Overview

This is my hands-on AWS project where I used Terraform to create and deploy a web server on Amazon Web Services (AWS).

The main objective of this project was to understand Infrastructure as Code (IaC) and learn how to automate AWS infrastructure creation instead of creating resources manually through the AWS Management Console.

Using Terraform, I created an EC2 instance, configured a Security Group, generated an SSH key pair, and installed the Apache web server using EC2 User Data.

After successful deployment, I accessed my website using the public IP address of the EC2 instance.

## 2. Technologies Used

- AWS (Amazon Web Services)
- Terraform
- Amazon EC2
- Amazon VPC
- AWS Security Groups
- AWS Key Pair
- Apache HTTP Server
- Linux / Bash Scripting
- Git and GitHub

## 3. Project Objectives

The objectives of this project were:

- Understand Infrastructure as Code (IaC).
- Learn how to use Terraform with AWS.
- Automate EC2 instance creation.
- Understand AWS VPC and Subnets.
- Create and configure Security Groups.
- Generate an SSH key pair using Terraform.
- Install Apache automatically using User Data.
- Host a basic website on an AWS EC2 instance.
- Access the website through a public IP address.

## 4. AWS Resources Created

 Resource                Purpose 


Default VPC            Provides the network 
Subnet                 Hosts the EC2 instance 
Key Pair               Allows SSH authentication 
Security Group         Controls inbound and outbound traffic 
EC2 Instance           Hosts the web server 
Apache HTTP Server   Serves the website 

## 5. Project Architecture

1. Terraform connects to AWS using the configured AWS credentials.
2. Terraform identifies the default VPC and its subnets.
3. Terraform generates an RSA private key and creates an AWS Key Pair.
4. Terraform creates a Security Group with HTTP, HTTPS and SSH rules.
5. Terraform launches an EC2 instance.
6. EC2 User Data automatically installs and starts Apache.
7. A basic HTML page is created inside the Apache web directory.
8. The website becomes accessible using the EC2 public IP address over HTTP.

## 6. Project Implementation

### Step 1: Configure AWS Provider

Configured AWS as the Terraform provider and selected the Mumbai region (ap-south-1).

### Step 2: Identify VPC and Subnets

Used Terraform data sources to identify the default VPC and its available subnets.

### Step 3: Generate SSH Key Pair

Used the Terraform TLS provider to generate an RSA private key and created an AWS Key Pair.

### Step 4: Create Security Group

Configured inbound rules for:

- Port 80 – HTTP
- Port 443 – HTTPS (only if site is https)
- Port 22 – SSH

### Step 5: Launch EC2 Instance

Created an EC2 instance using the selected AMI and t3.micro instance type.

### Step 6: Install Apache Using User Data

Used a Bash script in Terraform User Data to:

- Update system packages.
- Install Apache HTTP Server.
- Start Apache service.
- Enable Apache at system startup.
- Create a basic index.html page.

### Step 7: Test the Website

After successful deployment, copied the EC2 public IP address and opened it in a web browser.

The Apache web server displayed the welcome message generated through the Terraform configuration.

## 7. Terraform Commands Used


terraform init
terraform validate
terraform plan
terraform apply


To remove the resources after testing:


terraform destroy


## 8. Project Outcome

Successfully deployed a basic Apache web server on AWS EC2 using Terraform.

This project helped me understand how Infrastructure as Code works and how cloud resources can be created and managed through automation.

## 9. What I Learned

While working on this project, I learned:

- How Terraform works with AWS.
- How to use Terraform providers and data sources.
- How to create AWS infrastructure using code.
- How Security Groups control network traffic.
- How SSH key pairs are generated and used.
- How EC2 User Data automates server configuration.
- How to deploy and test a basic website on AWS.
- How to manage infrastructure using Terraform commands.

## 10. Future Improvements

I would like to improve this project by adding:

- Custom VPC with public and private subnets.
- Application Load Balancer.
- Auto Scaling Group.
- Route 53 domain configuration.
- HTTPS using SSL/TLS certificates.
- Terraform variables and reusable modules.
- Remote Terraform state management.

## 11. Author

This project was created as part of my practical learning in AWS Cloud Computing and Terraform.

**Project:** AWS EC2 Web Server Deployment using Terraform

**Region:** Asia Pacific (Mumbai) – ap-south-1

**Instance Type:** t3.micro

**Web Server:** Apache HTTP Server

**Automation Tool:** Terraform

## Project Architecture

![AWS Terraform Architecture](screenshots/project-architecture.png)