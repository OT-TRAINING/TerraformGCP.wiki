# Terraform State Management, Datasource:

In this lab, we will try to use a remote backend to store our tfstate file and see how we can fetch information for existing resources created in the Cloud account.

  - Create a GCS bucket with the name of {YOUR_TEAM_NAME}-tfstate manually.
  - Create a resource for VM Creation and Plan, apply it by using Terraform. Make sure you use default VPC for the VM Creation.
  - Configure Terraform Backend to save state file on your team GCS Bucket.
  - Instead of passing the default VPC id to the VM Creation Resource, fetch the default VPC id by using Data Source.
  - Create an output for default VPC as well by using Data Source in Terraform.

## Let's Begin Now

#### Create a GCS bucket with the name of {YOUR_TEAM_NAME}-tfstate manually.

<p> To complete this task, First we need to login into our GCP account. </p>

<p> Click on CREATE BUCKET button under STORAGE section. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab5_1.png">

<p> Enter the name of the bucket as suggested i.e. {YOUR_TEAM_NAME}-tfstate and click on "continue" button. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab5_2.png">

<p> Under this section you can choose Location of your choice and click on "continue" button. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab5_3.png">

<p> Choose storage as default and click on "continue" button. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab5_4.png">

<p> Access control should be "Fine-gained" and click on "continue" button. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab5_5.png">

<p> In advance section, leave everything as default and click on "Create" button. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab5_6.png">

<p> Your bucket should get created now and we can leave it for some time. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab5_7.png">


#### Create a resource for VM Creation and Plan, apply it by using Terraform. Make sure you use default VPC for the VM Creation.

<p> To perform this step we can simply use our previous code. </p>

<p> But there is one catch we need to see is we need to use already present VPC i.e. DEFAULT vpc instead of creating new one. </p>

<p> And as default vpc is not created using terraform so .tfstat file is not aware of this resource. </p>

<p> For now we will use the ID of the default VPC and will discuss after few minutes on how can we get it. </p>

<p> Please use below code to create new main.tf file now </p>

```bash
# Provider
provider "google" {
  credentials = file("creds.json")
  project     = "gcp-basic-305608"
  region      = "us-central1"
  zone        = var.zone_name
}

#VM creation 
resource "google_compute_instance" "vm_instance" {
  name         = "${var.resource_name}-instance"
  machine_type = var.machine_name
  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-10"
    }
  }
  network_interface {
    network = "projects/gcp-basic-305608/global/networks/default"         # // Here we are referencing the existing VPC ID that has not been created using terraform
    access_config {
    }
  }
  metadata = var.metadata_value
}
```
<p> Now again we can test our code again by running all the terraform commands till apply and make sure we are not hitting any error. </p>

<p> After running `terraform plan` command you will notice in logs that default VPC ID will also be present there as well </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab5_8.png">

<p> After successfully adding the command you can visit GCP portal and confirm if correct VPC has been attached with our instance. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab5_9.png">
 
<p> As this time we are able to successfully create the infra but what if 2 people are using the same infra and working on the same. </p>

<p> And as per our current situation, for both people tfstate file will be different and once change will not update on another one. </p>

<p> but terraform got this covered for you as well and you can store your tfstate file at common location where both people can access it at same time and we have only tfstate file to maintain. </p>

#### Configure terraform backend to save state file on your team GCS bucket.

<p> To achieve this task, First we need to add BACKEND block under `main.tf` file. </p> 

<p>Please add below code. </p>

```bash
terraform {
  backend "gcs" {
    bucket  = "{YOUR_TEAM_NAME}-tfstate"       # The bucket name you created few mins back.    
    credentials = "creds.json"                 # Creds file that we have provided you already
    prefix  = "terraform/{YOUR_TEAM_NAME}"     # Will suggest to look for the meaning of this by your own
  }
}
```

<p> Now again run all the terraform commands and build the VM again. </p>

<p> But this time your tfstate file will be present on common location, yes i.e. in the bucket which you mentioned in main.tf. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab5_10.png">

**Now we can move to our next task**

####  Instead of passing the default VPC id to the VM creation resource, fetch the default VPC id by using datasource.

<p> As we were discussing earlier what if we need to use values from the existing resource that has not been created by terraform but manually by us. </p>

**Here DATA block comes into the picture**

<p> Add below code into the main.tf file. </p>

```bash
data "google_compute_network" "default" {
  name = "default"
}
```
<p> By using above code we are simply calling the VPC named "default" from our GCP account </p>

<p> In VM resource creation section also We need to call data value instead of adding the VPC ID. </p>

<p> So full code will look like below in our main.tf now </p>

```bash
# Provider
provider "google" {
  credentials = file("creds.json")
  project     = "gcp-basic-305608"
  region      = "us-central1"
  zone        = var.zone_name
}

data "google_compute_network" "default" {
  name = "default"
}

#VM creation 
resource "google_compute_instance" "vm_instance" {
  name         = "${var.resource_name}-instance"
  machine_type = var.machine_name
  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-10"
    }
  }
  network_interface {
    network = data.google_compute_network.default.name
    access_config {
    }
  }
  metadata = var.metadata_value
}
```

<p> Now it is time to again run required terraform commands and find out if correct resource is getting created as per our expectation. </p>

**Now we are good to move to our next step.**

##### Create an output for default VPC as well by using datasource in terraform.

**To perform this task I would suggest you use our previous gained knowledge on terraform.**





