# AWS VPC Peering Project

## Project Overview
This hands-on AWS networking project demonstrates secure private communication between two Virtual Private Clouds (VPCs) using VPC Peering, EC2 instances, a Bastion Host, route tables and security groups.

## Project Architecture
![AWS VPC Peering Architecture](architecture/image.png)

## Technologies Used
- Amazon VPC
- Amazon EC2
- VPC Peering
- Internet Gateway
- Security Groups
- Route Tables
- Amazon Linux 2023
- SSH and Windows PowerShell

## Network Configuration

| Resource | CIDR / Private IP |
|---|---|
| VPC A | 10.10.0.0/16 |
| VPC B | 10.20.0.0/16 |
| Public Subnet A | 10.10.1.0/24 |
| Private Subnet A | 10.10.2.0/24 |
| Private Subnet B | 10.20.1.0/24 |
| Bastion Host | 10.10.1.10 |
| App-A | 10.10.2.10 |
| App-B | 10.20.1.10 |

**AWS Region:** Sydney (ap-southeast-2)

## Project Implementation
1. Created two isolated VPCs.
2. Configured public and private subnets.
3. Configured Internet Gateway and route tables.
4. Implemented restricted security group rules.
5. Launched three EC2 instances.
6. Established VPC Peering.
7. Configured private SSH access through a Bastion Host.
8. Tested bidirectional private connectivity.
9. Performed controlled failure and recovery testing.
10. Terminated EC2 instances and deleted the peering connection.

## Testing and Results

| Test | Result |
|---|---|
| Bastion Host SSH | Successful |
| Private App-A SSH | Successful |
| Initial ping without peering route | 100% packet loss |
| App-A to App-B ping | 0% packet loss |
| App-B to App-A ping | 0% packet loss |
| Private App-B SSH | Successful |
| Controlled security group failure | 100% packet loss |
| Connectivity after recovery | 0% packet loss |

## Security Implementation
- Restricted SSH access.
- Private application instances.
- Bastion Host for secure administrative access.
- Restricted ICMP communication.
- Private key retained on the local machine.

## Project Documentation
- [Architecture Diagram](architecture/)
- [Project Report](documentation/)
- [Testing Screenshots](screenshots/)

## Resource Cleanup
All three EC2 instances were terminated after successful testing. EBS volumes and Elastic IP addresses were checked, and the VPC Peering connection was deleted.

## Key Learnings
- AWS cloud networking
- VPC design and configuration
- Private cross-VPC communication
- Secure SSH access
- Network troubleshooting
- AWS resource and cost management

## Project Status
Completed

## Author
Atharv Shivshankar Ekade

AWS with DevOps Internship | Batch 2

Completed on 6 December 2026
