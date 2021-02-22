### Introduction to GCP Basics:

In this lab, we will try to create the complete infrastructure manually in GCP to see the problems in manual infratstructure creation.
 
> - Create a VPC network with name <team-name>-vpc and CIDR should be 10.0.0.0/8
> - Create two public subnetworks in VPC, with range
    - 10.0.0.0/9
    - 10.128.0.0/10
> - Create a Nat Gateway in your newly created VPC
> - Create two private subnetworks
    - 10.192.0.0/11
    - 10.224.0.0/12
> - Create routing for private subnets to send traffic through nat gateway
> - Create on VM inside you private subnet and install Nginx on it
> - Create a LoadBalancer on top of it to access the Nginx page