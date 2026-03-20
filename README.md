🌐 Secure 3-Tier WordPress Application on AWS

📌 Project Overview  
This project demonstrates how to deploy a **secure, highly available WordPress application** on AWS using a 3-tier architecture. The setup includes separation of public, application, and database layers, along with load balancing, auto-scaling, and secure database access.  

🧱 Architecture  
User → ALB (Public Layer) → Application Servers (Private Layer) → RDS (Database Layer)  
- **ALB** handles public HTTP/HTTPS traffic  
- **Application Servers** run WordPress in private subnets  
- **RDS** stores the WordPress database securely in private subnets  
- Security groups restrict access between layers  

🚀 Technologies Used  
- AWS VPC, Subnets, NAT Gateway, Internet Gateway  
- Amazon EC2 (Application Servers)  
- Amazon RDS (MySQL)  
- Application Load Balancer (ALB)  
- Auto Scaling Groups  
- AWS IAM  
- Route 53 & ACM (HTTPS)  

🔐 Key Features  
✅ Private application and database layers for security  
✅ ALB for high availability and load balancing  
✅ Auto-scaling for application servers  
✅ Secure database connectivity with RDS  
✅ HTTPS support via ACM  
✅ Monitoring via CloudWatch and notifications via SNS  

📂 Project Structure  
```text
/var/www/html
│── index.php
│── wp-admin/
│── wp-content/
│── wp-includes/
│── wp-config.php

⚙️ Setup Steps

Create VPC and Subnets

Public subnets for ALB

Private subnets for app servers

DB subnets for RDS

Configure Routing and Gateways

Internet Gateway for public subnets

NAT Gateway for private subnets

Launch Application Servers

Install HTTPD, PHP, MySQL client

Attach IAM role for SSM access

Deploy RDS Database

Create DB subnet group

Launch MySQL RDS in private subnets

Create WordPress database

Install WordPress

Download WordPress to /var/www/html

Configure wp-config.php with DB credentials

Create Load Balancer & Target Group

Add application servers to target group

Configure ALB listeners for HTTP/HTTPS

Set Up Auto Scaling

Create Auto Scaling Group using server AMI

Configure Domain & SSL

Route 53 for DNS

ACM certificate for HTTPS

🔍 Testing

Test Case	Expected Result
ALB DNS URL	✅ WordPress site loads
Direct EC2 URL	❌ Blocked if security groups restrict access
Database connectivity	✅ WordPress connects to RDS successfully

⚠️ Common Issues & How I Solved Them
❌ ALB health check failing (HTTP 500)

Cause: Incorrect database configuration in wp-config.php

Fix: Updated DB_NAME, DB_USER, DB_PASSWORD, and DB_HOST to match RDS database

❌ WordPress site not connecting to database

Cause: RDS security group blocked EC2 access

Fix: Allowed MySQL access from App Server security group only

🎯 Learning Outcomes

Designing secure 3-tier architecture on AWS

Deploying WordPress on private application servers

Configuring RDS and ensuring secure connectivity

Using ALB, Auto Scaling, Route 53, and ACM for high availability and HTTPS

Debugging ALB health check and DB connectivity issues

👨‍💻 Author
 
Jerwin Andro S
