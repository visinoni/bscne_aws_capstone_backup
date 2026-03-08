 BSCNE Hybrid Network Capstone

 Overview
This project demonstrates the design and deployment of a hybrid network environment combining an on-premises network simulated in GNS3 with a cloud network hosted in Amazon Web Services (AWS).

The architecture connects a local network to AWS infrastructure while demonstrating network segmentation, routing, and internet connectivity.

 AWS Cloud Infrastructure

The AWS environment was deployed in the **us-west-2** region and includes the following components:

 VPC
Hybrid-Corp-VPC  
CIDR: 10.50.0.0/16

 Subnets
Public-Subnet: 10.50.10.0/24  
Private-App-Subnet: 10.50.20.0/24  
Private-DB-Subnet: 10.50.30.0/24

 EC2 Instances
Client-Portal-Server (Public Web Server)  
Private-App-Server (Application Layer)  
Private-DB-Server (Database Layer)

 Security Groups
Web-SG
- SSH (22) from administrator IP
- HTTP (80) from anywhere

App-SG
- Internal access from web server

DB-SG
- Database access restricted to application server

 Routing
Public-Route-Table  
0.0.0.0/0 → Internet Gateway


 GNS3 On-Premises Network

The local network was simulated using GNS3.

 Devices
VPCS (PC1)  
Cloud node connected to tap0 interface

 Network Configuration
IP Address: 192.168.100.2  
Subnet Mask: 255.255.255.0  
Gateway: 192.168.100.1

 Connectivity Test
The following command was used to verify internet connectivity:

ping 8.8.8.8

Successful replies confirmed that traffic flows from the simulated host through the TAP interface, through the Linux host, and out to the internet via AWS.

 Network Architecture

VPCS (192.168.100.2)
        |
        |
     Cloud (tap0)
        |
Linux Host (EC2)
        |
AWS VPC
        |
Internet
 BSCNE Hybrid Network Capstone

 Overview
This project demonstrates the design and deployment of a hybrid network environment combining an on-premises network simulated in GNS3 with a cloud network hosted in Amazon Web Services (AWS).

The architecture connects a local network to AWS infrastructure while demonstrating network segmentation, routing, and internet connectivity.

 AWS Cloud Infrastructure

The AWS environment was deployed in the **us-west-2** region and includes the following components:

 VPC
Hybrid-Corp-VPC  
CIDR: 10.50.0.0/16

 Subnets
Public-Subnet: 10.50.10.0/24  
Private-App-Subnet: 10.50.20.0/24  
Private-DB-Subnet: 10.50.30.0/24

 EC2 Instances
Client-Portal-Server (Public Web Server)  
Private-App-Server (Application Layer)  
Private-DB-Server (Database Layer)

 Security Groups
Web-SG
- SSH (22) from administrator IP
- HTTP (80) from anywhere

App-SG
- Internal access from web server

DB-SG
- Database access restricted to application server

 Routing
Public-Route-Table  
0.0.0.0/0 → Internet Gateway


 GNS3 On-Premises Network

The local network was simulated using GNS3.

 Devices
VPCS (PC1)  
Cloud node connected to tap0 interface

 Network Configuration
IP Address: 192.168.100.2  
Subnet Mask: 255.255.255.0  
Gateway: 192.168.100.1

 Connectivity Test
The following command was used to verify internet connectivity:

ping 8.8.8.8

Successful replies confirmed that traffic flows from the simulated host through the TAP interface, through the Linux host, and out to the internet via AWS.

 Network Architecture

VPCS (192.168.100.2)
        |
        |
     Cloud (tap0)
        |
Linux Host (EC2)
        |
AWS VPC
        |
Internet



 Verification

The following screenshots were collected as proof of functionality:

• AWS VPC configuration  
• Subnet creation  
• Route table configuration  
• EC2 instances running  
• GNS3 topology  
• TAP interface configuration  
• Successful connectivity test (ping)


 Conclusion

This project successfully demonstrates a hybrid networking environment where an on-premises simulated network communicates with AWS cloud infrastructure. The lab confirms correct configuration of networking components, routing, and connectivity between the simulated environment and the internet.





 Verification

The following screenshots were collected as proof of functionality:

• AWS VPC configuration  
• Subnet creation  
• Route table configuration  
• EC2 instances running  
• GNS3 topology  
• TAP interface configuration  
• Successful connectivity test (ping)


 Conclusion

This project successfully demonstrates a hybrid networking environment where an on-premises simulated network communicates with AWS cloud infrastructure. The lab confirms correct configuration of networking components, routing, and connectivity between the simulated environment and the internet.
