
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
  name          = "{YOUR_TEAM_NAME}-subnetwork"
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
** As now we have understood the code now we can start digging into the commands of Terraform. **



