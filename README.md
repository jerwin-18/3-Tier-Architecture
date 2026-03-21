🌐 AWS 3-Tier Web Application Architecture (Highly Available & Scalable)

📌 Project Overview
This project demonstrates how to design and deploy a **3-tier architecture** on AWS for a dynamic WordPress application. The setup separates infrastructure into **presentation, application, and database layers**, ensuring scalability, security, and high availability.

The architecture uses services like **Application Load Balancer, EC2, RDS, Auto Scaling, and Route 53** to create a production-ready environment.

---

🧱 Architecture
User → Application Load Balancer → EC2 (App Layer) → RDS (Database Layer)

* Public Subnets → Load Balancer + NAT Gateway
* Private Subnets → Application Servers (WordPress on Apache)
* DB Subnets → Amazon RDS (MySQL)

---

🚀 Technologies Used

* AWS VPC
* Amazon EC2
* Application Load Balancer (ALB)
* Amazon RDS (MySQL)
* Auto Scaling Group
* IAM (SSM Role)
* Route 53
* AWS Certificate Manager (ACM)
* CloudWatch & SNS

---

🔐 Key Features
✅ Highly available architecture across multiple AZs
✅ Secure VPC with public and private subnets
✅ No direct access to application servers (private only)
✅ NAT Gateway for outbound internet access
✅ Load balancing using ALB
✅ Auto Scaling for dynamic traffic handling
✅ Secure database layer (RDS in private subnet)
✅ HTTPS enabled using SSL certificates
✅ Monitoring and alerts with CloudWatch & SNS

---

📂 Project Structure (Application Layer)
/var/www/html/
│── index.php
│── wp-config.php
│── wp-admin/
│── wp-content/
│── wp-includes/

---

⚙️ Setup Steps

1. Create VPC

* Define CIDR block
* Create public, private, and DB subnets across multiple AZs

2. Configure Networking

* Attach Internet Gateway to VPC
* Create NAT Gateway in public subnet
* Configure route tables for public and private access

3. Security Groups

* Load Balancer → Allow HTTP/HTTPS from internet
* App Servers → Allow traffic only from Load Balancer
* Database → Allow MySQL only from App Servers
* Bastion (optional) → SSH access

4. Launch Application Server

* Deploy EC2 instance in private subnet
* Attach IAM role (SSM access)
* Install Apache, PHP, and MariaDB client
* Deploy WordPress

5. Configure Database

* Create RDS instance
* Use DB subnet group (multi-AZ)
* Connect WordPress to RDS

6. Create AMI

* Create image of configured EC2 instance

7. Load Balancer Setup

* Create Target Group
* Register EC2 instances
* Create Application Load Balancer in public subnets

8. Auto Scaling

* Create Launch Template
* Configure Auto Scaling Group with ALB

9. Monitoring

* Configure CloudWatch alarms
* Set up SNS notifications

10. Domain & HTTPS

* Register domain in Route 53
* Request SSL certificate via ACM
* Attach HTTPS listener to ALB

---

🔍 Testing

| Test Case          | Expected Result                      |
| ------------------ | ------------------------------------ |
| ALB DNS URL        | ✅ WordPress loads                    |
| Direct EC2 access  | ❌ Not accessible                     |
| DB access from EC2 | ✅ Works                              |
| Scaling event      | ✅ New instances launch automatically |

---

⚠️ Common Issues & Fixes

❌ WordPress not loading via Load Balancer
Cause: Incorrect target group or health check path
Fix: Configure proper health check (e.g., /index.php or custom endpoint thats created vi healthcheck.php   ---->  

 <?php

http_response_code(200);

echo "OK";

?> 

❌ Database connection error
Cause: Wrong DB endpoint or security group rules
Fix: Verify RDS endpoint and allow access from app SG

❌ EC2 not reachable
Cause: Instance in private subnet
Fix: Use SSM Session Manager or Bastion host

❌ HTTP works but HTTPS fails
Cause: SSL not attached to ALB
Fix: Add HTTPS listener and attach ACM certificate

❌ 504 Gateway Timeout (CloudFront)
Cause: Protocol mismatch (CloudFront using HTTPS while backend uses HTTP)
Fix: Set Viewer Protocol Policy = HTTP Only and Origin Protocol Policy = HTTP Only

❌ Target group unhealthy
Cause: Incorrect health check path or application not responding
Fix: Configure valid health check path (e.g., /index.php or /healthcheck.php) and ensure httpd is running

---

🎯 Learning Outcomes

* Designing secure and scalable AWS architectures
* Understanding VPC networking and subnet isolation
* Implementing 3-tier architecture (web, app, database)
* Configuring Load Balancer and Auto Scaling
* Deploying WordPress in a production-like setup
* Troubleshooting real-world cloud issues

---

👨‍💻 Author
Jerwin Andro S

GitHub: https://github.com/jerwin-18/3-Tier-Architecture.git
