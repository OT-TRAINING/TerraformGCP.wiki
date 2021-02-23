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
* Ask your instructor to create a GCP account for your team leader

#### Login into your GCP account using the credentials provided by the instructor and make sure you select GCP-Basic as a project.

![](https://github.com/OT-TRAINING/TerraformGCP/blob/main/images/gcp-project.png)

#### Create a VPC with team_name-vpc and create subnets with these range respectively

- 10.0.0.0/9 - team_name-public-subnet-1
- 10.128.0.0/10 - team_name-public-subnet-2
- 10.192.0.0/11 - team_name-private-subnet-1
- 10.224.0.0/12 - team_name-private-subnet-2

![](https://github.com/OT-TRAINING/TerraformGCP/blob/main/images/gcp-subnet.png)

Don't change anything else and make sure to click on "Done" after adding subnet

#### Create a Nat Gateway in GCP account with the name team_name-ngw and make sure you create router as well with the name team_name-router

![](https://github.com/OT-TRAINING/TerraformGCP/blob/main/images/gcp-ngw.png)

#### After Nat Gateway creation, we have to create an instance template with name team_name-instance. Don't Create right now

![](https://github.com/OT-TRAINING/TerraformGCP/blob/main/images/gcp-instance-tempate-1.png)

#### Make this changes in instance network section

![](https://github.com/OT-TRAINING/TerraformGCP/blob/main/images/tony-stark-instance-template-2.png)

#### Also, add these lines of script in startup section of instance

```shell
sudo apt-get update -y
sudo apt-get install nginx -y
```

![](https://github.com/OT-TRAINING/TerraformGCP/blob/main/images/gcp-instance-template-3.png)

#### Once the instance is created, we have to create an instance group with name team_name-instance-group. Let's create it. Make sure you select "New unmanaged instance group"

![](https://github.com/OT-TRAINING/TerraformGCP/blob/main/images/gcp-instance-group-1.png)

#### In last, we can create the load balancer now to access the application. Select HTTP(S) Load Balancing. Name your load balancer team_name-lb.

![](https://github.com/OT-TRAINING/TerraformGCP/blob/main/images/gcp-lb-1.png)

![](https://github.com/OT-TRAINING/TerraformGCP/blob/main/images/gcp-lb-2.png)
