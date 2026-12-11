# 3TIER-HA-WEBAPP
Highly Available Three-Tier AWS Web Application- AWS
# Highly Available Three-Tier AWS Web Application
<img width="1344" height="756" alt="Highly Available Three-Tier AWS Web Application" src="https://github.com/user-attachments/assets/818f5be1-b92f-4b97-8435-3f7408879158" />
## Architecture Overview
Built a highly available three-tier web application across two Availability Zones inside a custom VPC (`10.10.0.0/16`) with dedicated **Presentation (Public)**, **Application (Private App)**, and **Data (Private DB)** subnet tiers.

## Application Tier (EC2 + User Data)
- Deployed private EC2 instances (`t3.micro`) across two Availability Zones with no public IP addresses and no SSH key pair required.
- Used `scripts/user-data.sh` at launch to update packages, install and enable `httpd`, and generate the test web page automatically.
<img width="1158" height="844" alt="2Tier-Instances" src="https://github.com/user-attachments/assets/c882d7e2-1cbb-4f96-b567-1d134e023bb9" />

## Verification & Load Balancing Test
- The User Data script fetched an IMDSv2 token and queried the instance Availability Zone so each server displayed its own AZ on `/var/www/html/index.html`.
- [Script-userdata.sh](https://github.com/user-attachments/files/36232009/Script-userdata.sh)
#!/bin/bash
dnf update -y
dnf install -y httpd
systemctl start httpd
systemctl enable httpd
TOKEN=$(curl -s -X PUT "http://169.254.169.254/latest/api/token" -H "X-aws-ec2-metadata-token-ttl-seconds: 21600")
AZ=$(curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/placement/availability-zone)
echo "<h1>3-Tier App Server Active in $AZ</h1>" > /var/www/html/index.html
- Refreshing `http://<ThreeTier-ALB-DNS-Name>` in a browser confirmed healthy targets and traffic distribution across Availability Zones.
- <img width="1164" height="895" alt="Loadbalancer-Active" src="https://github.com/user-attachments/assets/c11925ba-db2b-426b-bfc8-10236bf8e420" />

## Tier Breakdown & Security Controls
- **Tier 1 — Presentation:** Internet-facing Application Load Balancer (`ThreeTier-ALB`) in two public subnets (`10.10.1.0/24`, `10.10.2.0/24`) with `ALB-SG` allowing HTTP (`Port 80`) from `0.0.0.0/0`.
- <img width="1193" height="916" alt="3Tier-LB-Internetfacing" src="https://github.com/user-attachments/assets/2e2e2eba-2d4d-4a34-8941-0436a2f06383" />

- **Tier 2 — Application:** Two private EC2 instances (`t3.micro`) in `10.10.11.0/24` and `10.10.12.0/24` with no public IPs, `AppTier-SG` allowing HTTP (`Port 80`) only from `ALB-SG`, IAM role (`ThreeTier-App-Role`), and private S3 access via an S3 Gateway Endpoint.
- <img width="1116" height="830" alt="S3-bucket-storage" src="https://github.com/user-attachments/assets/fadd01a3-08cb-4053-8d96-62943b9e79d9" />

- **Tier 3 — Data:** Amazon RDS MySQL (`threetier-mysql-db`, `db.t3.micro`) in a private DB subnet group (`10.10.21.0/24`, `10.10.22.0/24`) with **Public access: No** and `DBTier-SG` allowing MySQL (`Port 3306`) only from `AppTier-SG`.
-<img width="1157" height="819" alt="subnets" src="https://github.com/user-attachments/assets/aea83b79-c5ce-4b81-b0a5-1937aa75bbe1" />

## Verification
- Confirmed both EC2 targets in `ThreeTier-TG` passed health checks.
- <img width="1147" height="880" alt="TargetGroupHealth" src="https://github.com/user-attachments/assets/6fc436c2-c03d-4553-9099-999a2c125231" />
- Verified browser traffic to `http://<ALB-DNS-Name>` load-balanced across both Availability Zones.
- <img width="1141" height="893" alt="IAM-role 2tier instance" src="https://github.com/user-attachments/assets/58ecf699-e6e7-412a-b1f6-7e51833b0d2f" />

- Confirmed RDS is non-publicly accessible and isolated in private database subnets.

## WEbserver AZ 1 & 2
<img width="952" height="428" alt="AppServer- Active in HA zone 1" src="https://github.com/user-attachments/assets/d0063869-bffd-423d-a8c1-b01e2b6a6329" />


<img width="955" height="424" alt="AppServer Active in AZ 2" src="https://github.com/user-attachments/assets/4f147de7-821f-4223-97a5-d5e377373d60" />


