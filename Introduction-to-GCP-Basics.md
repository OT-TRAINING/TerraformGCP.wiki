## Introduction to GCP Basics

In this lab, we will try to create the complete infrastructure manually in GCP to see the problems in manual infrastructure creation.

  - Create a VPC network with the name team_name-vpc and CIDR should be 10.0.0.0/8
  - Create two public subnetworks in VPC, with a range
    - 10.0.0.0/9
    - 10.128.0.0/10
  - Create a Nat Gateway in your newly created VPC
  - Create two private subnetworks
    - 10.192.0.0/11
    - 10.224.0.0/12
  - Create routing for private subnets to send traffic through nat gateway
  - Create one VM inside your private subnet and install Nginx on it
  - Create a LoadBalancer on top of it to access the Nginx page

## Before You Begin

### Prerequisites 

* GCP Account

<p align="center">
<img height="300" img src="https://www.acesdv.org/wp-content/uploads/2018/06/Its-time..png">
</p>

## Login into your GCP Account and start with following Stages : 

**Step 1:** Create a VPC network with "your-team_name-vpc" 
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/vpc_1.png">
</p>

**Step 2:** Create two public subnetworks in VPC, with range
    - 10.0.0.0/9
    - 10.128.0.0/10

<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/vpc_2.png">
</p>

**Step 3:** Create two private subnetworks
    - 10.192.0.0/11
    - 10.224.0.0/12
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/vpc_3.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/vpc_4.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/firewall.png">
</p>



**Step 4:** Create a Nat Gateway in your newly created VPC
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/NAT.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/NAT_1.png">
</p>

**Step 5:** Create routing for private subnets to send traffic through NAT Gateway
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/route.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/route_1.png">
</p>

**Step 6:** Create a VM inside your private subnet and install Nginx on it
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/private_instance.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/private_instance_1.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/private_instance_3.png">
</p>

**Step 7:** Create a LoadBalancer on top of it to access the Nginx page
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/external_ip.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/reserved_ip.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/template_1.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/template_2.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/template_3.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/instance_group1.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/instance_group_2.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lb_1.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lb_2.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lb_3.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lb_4.png">
</p>
<p align="center">
<img height="500" img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/Screenshot%20from%202021-02-22%2023-49-37.png">
</p>
