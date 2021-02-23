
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

<p> First Let's create one file with name "main.tf" and enter the below code in the file </p>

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
  nam = "{YOUR_TEAM_NAME}-vpc"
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

**Note: Please make sure to replace {YOUR_TEAM_NAME} with your correct team name to all 3 places.**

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
<p> To achieve this step we need to run INIT command of terraform. </p>

```bash
terraform init
```
<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_1.png">

<p> After running above command we can see the hidden ".terraform/" directory generated and that is having information about provider and required plugins </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_2.png">


#### Validate the resource section for VM creation.
<p> To achieve this step we need to run VALIDATE command of terraform. </p>

```bash
terraform validate
```
<p> By running above command we can make sure that our tertaform code in not having any compilation error. </p> 

<p> As in VPC section, there was one error where we mentioned "nam" instead of "name", So it gave us very detailed error. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_3.png">

<p> We can now replace the vpc code with below code. </p>

```bash
#VPC creation
resource "google_compute_network" "vpc_network" {
  name = "${var.resource_name}-vpc"
}
```

<p> Now we can run validate command again to see if code is fixed. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_4.png">

**Yes, It is fix now.**

#### Make sure the indentation of hcl language is fine.
<p> To achieve this step we need to run FMT command of terraform. </p>

```bash
terraform fmt --diff
```
<p> By running fmt command we can make sure that format and indentation of our code is fine as It makes it easier to read. </p>

**Note: This command is not required if you do not care about indentation.**  

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_5.png">

#### Plan the infrastructure by using terraform.
<p> To achieve this step we need to run PLAN command of terraform. </p>

<p> By running this command we can create execution plan and we can also save this in a file using -out flag </p>

```bash
terraform plan -out myplan
```

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_6.png">

<p> Now our plan has stored in "myplan" file and now we can simply use this file to apply the terraform code </p>

#### Create the Infrastructure using Terraform.
<p> To achieve this step we need to run APPLY command of terraform. </p>

```bash
terraform apply myplan
```

<p> After success of this command, VPC, Subnetwork and VM should get created on GCP. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_7.png">

#### Add another resource section for Firewall creation in GCP.
<p> Now we can add below terraform code of "Firewall" creation with our existing code. </p>

```bash
#Firewall Creation
resource "google_compute_firewall" "default_firewall" {
  name    = "{YOUR_TEAM_NAME}-firewall"
  network = google_compute_network.vpc_network.name
  allow {
    protocol = "icmp"
  }
  allow {
    protocol = "tcp"
    ports    = ["80", "8080", "1000-2000"]
  }
  source_tags = ["web"]
}
```
**Note: Please make sure to replace {YOUR_TEAM_NAME} with your correct team name.**

<p> We can again run the VALIDATE command to make sure that we are not having any compile error in our code. </p>

```bash
terraform validate
```
<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_8.png">

<p> If everything looks good then we are good to move with next step. </p>

#### Plan the new changes and observe what exactly is getting changed.
<p> Now we can run PLAN command again to see what is getting changed. </p>

```bash
terraform plan -out myplan
```

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_9.png">

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_10.png">

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_11.png">

<p> By looking to the above images we can see that one resource is getting added this time and i.e. Firewall. </p>

#### Update the new changes by using Terraform.
<p> Now we can update the changes by running APPLY command </p>

```bash
terraform apply myplan
```
<p> It should simply add the firewall. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_12.png">

#### Destroy the complete Infrastructure.
<p> As we have tested everything so it's time to destroy our infrastructure using DESTROY command of terraform. </p>

```bash
terraform destroy
```

<p> After running this command terraform will ask for your approval and you can give it by entering yes </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_13.png">

<p> Or we can use "--auto-approve" flag to avoid this approval. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_14.png">

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab3_15.png">



