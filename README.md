# Cloud_Architecture_lab3
Cloud_Arch_lab3

Design a solution for a multi-tier web application to meet the following requirements:

1. VPC Configuration:

The application will be launched in a VPC with CIDR block 10.0.0.0/16.

Create 2 Public Subnets in two different Availability Zones (AZs):

10.0.10.0/24 and 10.0.20.0/24


Create 2 Private Subnets in the same AZs as above:

10.0.100.0/24 and 10.0.200.0/24

2. EC2 Instances:

Launch two EBS-backed EC2 instances, one in each of the two AZs.

These instances will serve as the Web and Application tiers.

They should be accessible from the Internet.
3. VPC Security Design:

Ensure access control at Layer 4 (Transport Layer) at both subnet and compute level

5. The Domain name will be registered with AWS.


6. The application will have users across the globe. Ensure that the solution has a way of ensuring good performance for users in remote locations too.


