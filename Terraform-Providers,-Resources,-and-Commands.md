
# Terraform Providers, Resources, and Commands:

<p> In this lab, We will configure GCP as Terraform Provider and Create some Resources with it, Also, we will evaluate different terraform commands: </p>

* Configure GCP as a provider and download the Terraform plugin for GCP. 
* Validate the resource section for VM creation.
* Make sure the indentation of HCL Language is fine.
* Plan the infrastructure by using Terraform.
* Create the infrastructure using Terraform.
* Add another resource section for Firewall creation in GCP.
* Plan the new changes and observe what exactly is getting changed.
* Update the new changes by using Terraform.
* Destroy the complete infrastructure.

## Let's Begin Now

<p> For the start we must have terraform code written in HCL Language to create basic infrastructure like VPC, Subnet and VM. </p>

```bash
# Provider
provider "google" {
  credentials = file("/tmp/creds.json")
  project     = "gcp-basic-305608"
  region      = "us-central1"
  zone        = "us-central1-c"
}

terraform {
  backend "local" {
    path = "/tmp/terraform.tfstate"
  }
}

#VPC creation
resource "google_compute_network" "vpc_network" {
  name = "{YOUR_TEAM_NAME}-vpc"
}

#Subnetwork creation
resource "google_compute_subnetwork" "subnet-1" {
  name        = "{YOUR_TEAM_NAME}-subnetwork"
  ip_cidr_range = "10.2.0.0/16"
  region        = "us-central1"
  network    = google_compute_network.vpc_network.id
  secondary_ip_range {
    range_name    = "tf-test-secondary-range-update1"
    ip_cidr_range = "192.168.10.0/24"
  }
}

#VM creation 
resource "google_compute_instance" "vm_instance" {
  name         = "{YOUR_TEAM_NAME}-instance"
  machine_type = "f1-micro"
  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-10"
    }
  }
  network_interface {
    network = google_compute_network.vpc_network.name
    access_config {
    }
  }
}
```
**Do not worry if anything is not clear in above code as we will be discussing it step by step.**

### Provider Section
<p> In this section we will be mentioning the provider name which we will be using as here we are using "Google". </p>

```bash
# Provider
provider "google" {
  credentials = file("/tmp/creds.json")
  project     = "gcp-basic-305608"          \\ Mentioning Project ID here
  region      = "us-central1"               \\ Region where we want to deploy/destroy infrastricture
  zone        = "us-central1-c"             \\ Zone where we want to deploy/destroy infrastricture
}
```

### Resource Creation
<p> By using below code we will be creating VPC, Subnet and VM </p>

** Note: Please make sure to replace {YOUR_TEAM_NAME} with your correct team name to all 3 places. **

```bash
#VPC creation
resource "google_compute_network" "vpc_network" {
  name = "**{YOUR_TEAM_NAME}**-vpc"
}

#Subnetwork creation
resource "google_compute_subnetwork" "subnet-1" {
  name          = "**{YOUR_TEAM_NAME}**-subnetwork"
  ip_cidr_range = "10.2.0.0/16"
  region        = "us-central1"
  network       = google_compute_network.vpc_network.id
  secondary_ip_range {
    range_name    = "tf-test-secondary-range-update1"
    ip_cidr_range = "192.168.10.0/24"
  }
}

#VM creation 
resource "google_compute_instance" "vm_instance" {
  name         = "**{YOUR_TEAM_NAME}**-instance"
  machine_type = "f1-micro"
  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-10"
    }
  }
  network_interface {
    network = google_compute_network.vpc_network.name
    access_config {
    }
  }
}
```

**As now we have understood the code now we can start digging into the commands of Terraform.**

<p align="center">
<img height="300" img src="https://www.acesdv.org/wp-content/uploads/2018/06/Its-time..png">
</p>

#### Configure GCP as a provider and download the Terraform plugin for GCP. 
<p> To acheive this step we need to run INIT command of terraform. </p>

```bash
terraform init
```
<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_1.png">

<p> After running above command we can see the hidden ".terraform/" directory generated and that is having information about provider and required plugins </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_2.png">


#### Validate the resource section for VM creation.
<p> To acheive this step we need to run VALIDATE command of terraform. </p>

```bash
terraform validate
```
<p> By running above command we can make sure that our tertaform code in not having any compilation error. </p> 



<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_3.png">


#### Make sure the indentation of hcl language is fine.
<p> To acheive this step we need to run FMT command of terraform. </p>

```bash
terraform fmt
```
<p> By running fmt command we can make sure that format and indentation of our code is fine as It makes it easier to read. </p>

**Note: This command is not required if you do not care about indentation.**  

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_4.png">

