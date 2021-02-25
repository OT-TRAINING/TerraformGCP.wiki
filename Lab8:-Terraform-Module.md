# Terraform Module:

In this lab, we will use the module to increase the Re-usability of Terraform Resources.
- Create a VPC Module and make all parameters as Variables
- Create a Subnetwork Module and make all parameters as Variables
- Create a VM Module and make all parameters as Variables
- Create an Integrator module in which we are calling the VPC, Subnetwork, and VM Module
- Reference the Integrator Module and create the resources with {YOUR_TEAM_NAME}

#### Lets Begin Now

<p> In this Lab we will be creating sub modules and main modules and calling them all from one place. </p>

<p> First Lets create directory structure that we will be using as for each module we should have separate directory. </p>

<p> After creation of Modules and setup them all Directory Structure should look like below image. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab8_1.png">

### Create a VPC Module and make all parameters as Variables.

<p> Now for VPC, As we saw in directory structure image, we will create one VPC directory under modules directory. <p>

<p> And under VPC we need to create 3 files where we will be putting our code. </p>sh

```bash
mkdir VPC
```

```bash
touch main.tf variable.tf output.tf
```
<p> Above command will create the directory and required files. </p>

<p> Now it is time when we need to enter the code into the files for VPC. </p>


**In main.tf**

```bash
resource "google_compute_network" "vpc_network" {
  name                    = "${var.resource_name}-vpc"
  auto_create_subnetworks = var.auto_create_subnetworks
  routing_mode            = var.routing_mode
  description             = var.description
}
```

**In variable.tf**

```bash
variable "resource_name" {
  type        = string
  description = "Give the resource name"
}

variable "routing_mode" {
  type        = string
  default     = "GLOBAL"
  description = "The network routing mode (default 'GLOBAL')"
}

variable "description" {
  type        = string
  description = "An optional description of this resource. The resource must be recreated to modify this field."
  default     = ""
}

variable "auto_create_subnetworks" {
  type        = bool
  description = "When set to true, the network is created in 'auto subnet mode' and it will create a subnet for each region automatically across the 10.128.0.0/9 address range. When set to false, the network is created in 'custom subnet mode' so the user can explicitly connect subnetwork resources."
  default     = true
}
```

**In output.tf**

```bash
output "vpc" {
  value       = google_compute_network.vpc_network
  description = "The VPC resource being created"
}

output "vpc_name" {
  value       = google_compute_network.vpc_network.name
  description = "The name of the VPC being created"
}
```
**One thing to note here is that all the values those we require for another module or want to use somewhere else also get mentioned in output block. As in above we will be needing VPC_Name for VM and SubNetwork creation so we created the output of that**


<p> And after saving the code into the files our VPC module is ready and now we just need to call it. </p>

<p> Now we need to follow the same process for SubNetwork and VM module. </p>

<p> For VM and Subnetwork we will just give the code and you have to decide where you want to keep it and on which file you want to keep the data. </p>

#### Create a Subnetwork Module and make all parameters as Variables

```bash
resource "google_compute_subnetwork" "subnetwork" {
  name          = "${var.resource_name}-subnetwork"
  ip_cidr_range = var.primary_cidr
  network       = var.vpc_name
  secondary_ip_range {
    range_name    = var.secondary_range_name
    ip_cidr_range = var.secondary_cidr
  }
}
```

```bash
variable "resource_name" {
  type        = string
  description = "Give the resource name"
}

variable "vpc_name" {
  description = "The name of the network where subnets will be created"
}

variable "primary_cidr" {
  type        = string
  description = "Enter Primary CIDR Range here"
  default     = "10.27.0.0/16"
}

variable "region_name" {
  type        = string
  description = "Enter Region here"
  default     = "asia-east1"
}

variable "secondary_cidr" {
  type        = string
  description = "Enter Secondary CIDR Range here"
  default     = "192.168.68.0/24"
}

variable "secondary_range_name" {
  type        = string
  description = "Enter Secondary Range Name here"
  default     = "tf-test-secondary-range-update1"
}
```

```bash
output "subnets" {
  value       = google_compute_subnetwork.subnetwork
  description = "The created subnet resources"
}
```

<p> Please choose where you want to keep above code and on which file or which directory. </p>

#### Create a VM Module and make all parameters as Variables

<p> Same approach is required for VM as well from your side. </p>

```bash
resource "google_compute_instance" "vm_instance" {
  name         = "${var.resource_name}-instance"
  machine_type = var.machine_type
  zone         = "asia-east1-a"
  boot_disk {
    initialize_params {
      image = var.image_name
    }
  }
  network_interface {
    network = var.vpc_name
    access_config {
    }
  }
}
```

```bash
variable "resource_name" {
  type        = string
  description = "Give the resource name"
}

variable "vpc_name" {
  description = "The name of the network where subnets will be created"
}

variable "machine_type" {
  type        = string
  description = "Enter the machine type here"
  default     = "f1-micro"
}

variable "image_name" {
  type        = string
  description = "Enter the image name here"
  default     = "debian-cloud/debian-10"
}
```

```bash
output "vm" {
  value       = google_compute_instance.vm_instance
  description = "The VM resource being created"
}

output "vm_name" {
  value       = google_compute_instance.vm_instance.name
  description = "The name of the VM being created"
}
```

<p> Put above files on correct place as per your understanding. </p>

<p> As now we have created our all three modules so it's time when we create one new major module where we will be calling our same kind of module. </p>

<p> To understand the need to this step we can think of a big infra where we are having frontend and backend so at that time we can create 2 places where at one place we will be keeping all modules related to frontend and at another realted to backend. </p>

<p> So that it is easy when we want to make update on one side only or if there is anything that needs to be updated for entire backend modules so I need to copy/paste the same thing again and again and I can do it changing that by one place only. </p>

#### Create an Integrator module in which we are calling the VPC, Subnetwork, and VM Module

<p> Here what we did is we crated sperate directory them modules with name infra and in that again we created one main.tf and variable.tf. </p>

<p> Lets create those as well. </p>

```bash
mkdir infra
```

```bash
touch main.tf variable.tf
```

<p> Now it's time to fill these files with terraform code. </p>

**In main.tf**

```bash
module "vpc_module" {
  source        = "../modules/VPC"
  resource_name = var.resource_name
}

module "subnet_module" {
  source        = "../modules/SubNetwork"
  vpc_name      = module.vpc_module.vpc_name
  resource_name = var.resource_name
}

module "vm_module" {
  source        = "../modules/VM"
  vpc_name      = module.vpc_module.vpc_name
  resource_name = var.resource_name
}
```

**For VM and Subnet we call calling the value of VPC_Name from VPC module.**

**Here also for key side we call the variable that we create under module section of VM/SubNetwork and for value side we are calling <module.moduleNameFromWhereYouWantToGetTheValue.OutputBlockNameOfThatSpecificModule>**

<p> Hoping above mention part is clear </p>

<p> Id you will notice that here we are just calling modules by using source key and giving the path of the module in value. </p>

<p> As Resource Name we want to keep the same so we will be declaring it here so that in-case we want to change the name of resource so we need not to change it for all modules separately. </p>

**In variable.tf**

```bash
variable "resource_name" {
  type        = string
  description = "Give the resource name"
}
```

<p> Now we are done with our major module creation as well. <p>

<p> Now it is the time when we call the major module as well or we can say final place where we will be calling all major modules. </p>


#### Reference the Integrator Module and create the resources with {YOUR_TEAM_NAME}

<p> Let's come out from infra directory as well and here create the main.tf, varibale.tf and terraform.tfvars file. </p>

**In main.tf**

```bash
# Provider
provider "google" {
  credentials = file("creds.json")
  project     = var.project_id
  region      = var.region_name
  zone        = var.region_name
}

# Calling main module
module "final_one" {
  source        = "./infra"
  resource_name = "test"
}
```

**In variable.tf**

```bash
variable "project_id" {
  type        = string
  description = "Enter Id of project where we will be setting up our infrastructure"
}

variable "region_name" {
  type        = string
  description = "Enter Region here"
}

variable "zone_name" {
  type        = string
  description = "Enter the zone name where you want your resources"
}
```

**In terraform.tfvars**

```bash
zone_name   = "asia-east1-c"
region_name = "asia-east1"
project_id  = "gcp-basic-305608"
```

<p> Now we have filled the required values and we are good to compile our code. </p>

<p> Now run all the terraform command and fixed the errors if you are getting any. </p>

**Happy Terraforming**



