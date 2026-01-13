\# AWS Terraform Infrastructure – VPC, EC2 \& RDS



In this project, I built a complete AWS cloud environment using Terraform with a

production-style infrastructure design.



I used Terraform to provision a Virtual Private Cloud (VPC), public and private

subnets, an EC2 web server, and an Amazon RDS database with proper networking and

security isolation.



\## AWS Services Used

\- Amazon VPC  

\- Amazon EC2  

\- Amazon RDS (MySQL)  

\- Amazon Subnets (Public \& Private)  

\- Amazon Internet Gateway  

\- Amazon Route Tables  

\- AWS Security Groups  

\- Terraform (Infrastructure as Code)



\## Architecture

User → Internet Gateway → Public Subnet → EC2  

&nbsp;                                       ↓  

&nbsp;                                Private Subnets → RDS  



\## What I built

\- A custom VPC with isolated networking  

\- A public subnet for the web server  

\- Two private subnets for the RDS database  

\- An EC2 instance running in the public subnet  

\- An RDS MySQL database secured inside private subnets  

\- Security groups controlling inbound and outbound access  

\- Fully automated infrastructure using Terraform  



\## Why I built this

I built this project to understand how real production AWS environments are

designed and deployed using Infrastructure as Code. It helped me practice

networking, security, cloud architecture, and automated provisioning, which are

core skills for Cloud Support and Cloud Operations roles.



