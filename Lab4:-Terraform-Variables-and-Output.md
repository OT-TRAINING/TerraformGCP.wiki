# Terraform Variables and Output:

<p> In this lab, we will try to make our code more generic to enhance re-usability. </p>

  - Variablize the resource block for VM creation and make variable these attributes
    - name
    - machine_type
    - zone
    - metadata
  - After updating the code of terraform, apply the changes.
  - Create a tfvars file and use it as variable file argument with terraform.
  - Once the changes have been applied, create output for these attributes
    - id
    - instance_id
    - network_interface.0.network_ip
  - Apply the output changes
  - Verify the changes by terraform output command
  - Create a resource for network and pass the network id as reference to subnetwork resource

## Let's Begin Now

<p> To start with this lab first we need to create two files with names variable.tf, output.tf and terraform.tfvars file. </p>
<p> After creating the files, we have to copy the below mentioned code in required files. </p>

**In variable.tf**
```bash
variable "resource_name" {
  type        = string
  description = "We can mention the resource name here"
  default     = "{YOUR_TEAM_NAME}"
}

variable "zone_name" {
  type        = string
  description = "Enter the zone name where you want your resources"
}
```
**Please create the other 2 variables (machine_name and metadata) with reference of above examples.**

<p> In above code if you notice that we have provided "default" value section for all variables except "zone_name" as this we want to keep as secret and do not want to keep it in variable.tf file. </p>

<p> If we do not mention value in variables then it looks for the value in "terraform.tfvars" file before asking us to enter the value while running code on console. </p>

<p> Yes, You are thinking right!! Now we have to create "terraform.tfvars" file and mention the value of "zone_name" their only. </p>

**In terraform.tfvars**
```bash
zone_name = "us-central1-c"
```

**In terraform.tfvars file we store secret code that we want as variable but do not want on VCS.**

<p> As we have created variables then we need to call them as well in our "main.tf" file so that these values can be used. </p>

**In main.tf**
```bash
# Provider
provider "google" {
  credentials = file("/tmp/creds.json")
  project     = "gcp-basic-305608"
  region      = "us-central1"
  zone        = var.zone_name
}

#VPC creation
resource "google_compute_network" "vpc_network" {
  name = "${var.resource_name}-vpc"
}

#VM creation 
resource "google_compute_instance" "vm_instance" {
  name         = "${var.resource_name}-instance"
  machine_type = "f1-micro"
  zone         = var.zone_name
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
  metadata = {
       env = "dev"
  }
}
```
**Please make the required updates on main.tf file as well.**

#### After updating the code of terraform, apply the changes.

<p> As now we have created all the required values so now we are good to use the APPLY code. </p>

**Let's revise the commands again**

```bash
terraform init
```

```bash
terraform validate
```

```bash
terraform fmt
```

```bash
terraform plan -out myplan
```

```bash
terraform apply --auto-approve myplan
```

**If we are having any doubts about the above mentioned commands then please revise earlier wiki again before moving forward.**

<p> After running PLAN command you will see that values of variables getting used on your console. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab4_1.png">

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab4_2.png">

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab4_3.png">

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab4_4.png">

<p> Apply command will deploy the code on GCP with the name mentioned in variables </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab4_5.png">


**That was all about variables**

#### Now let's get some outputs from the code as well

<p> For the output we need to create output.tf file </p>

**In output.tf**

```bash
output "id" {
  value = google_compute_instance.vm_instance.id
}
```
**Please create the other 2 outputs (instance_id and network_interface.0.network_ip) with reference of above examples.**

<p> Now we are good to apply the changes again </p>

<p> It means that we again need to run the below commands </p>

```bash
terraform init
```

```bash
terraform validate
```

```bash
terraform fmt
```

```bash
terraform plan -out myplan
```

```bash
terraform apply --auto-approve myplan
``` 

<p> As everything got created successfully now we can use OUTPUT command of terraform to see the output values. </p>

```bash
terraform output
```
<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab4_7.png">

<p> You can also see the same on stdout after running "terraform apply" command as well. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab4_6.png">

<p> So this is how easily we can generate the outputs in terraform. We will discuss about more use cases on output in future labs. </p>

## Create a resource for network and pass the network id as reference to subnetwork resource.

<p> This task we have performed multiple times but this is time when we should understand this as well from code. </p>

#### Let's say we need to add block for subnetwork creation as well.

<p> Now for subnetetwork, we will be needing the ID of VPC network as subnetwork always has to be under any VPC. </p>

<p> So now terraform referencing comes into the picture. </p>

<p> Please add below code in main.tf and add the value at the place of NETWORK where as of now {FILL_HERE} is mentioned </p>

```bash
#Subnetwork creation
resource "google_compute_subnetwork" "subnet-1" {
  name          = "${var.resource_name}-subnetwork"
  ip_cidr_range = "10.2.0.0/16"
  region        = "us-central1"
  network       = {FILL_HERE}  // We need to call the ID of VPC here
  secondary_ip_range {
    range_name    = "tf-test-secondary-range-update1"
    ip_cidr_range = "192.168.10.0/24"
  }
}
```

<p> Now you see!! This is how much easy it is to use terraform reference as well. </p>

<p> Now again we can test our code again by running all the terraform commands till apply and make sure we are not hitting any error </p>

**This is the end of this lab. Please do not forget to run DESTROY command in the end.**
