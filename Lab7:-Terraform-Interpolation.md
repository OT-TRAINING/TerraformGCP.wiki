## Terraform Interpolation

In this lab, we will try to understand and implement the different terraform loops and interpolation.
  - Create a resource to create 2 VMs using the count loop
  - Once the VM is created and you have validated it, please delete it
  - Create a resource which will take a list as input and create Virtual Machines with those names. Hint:- for_each can be used in this
  - Create a mapping between the VM instance ID and it's IP using the for loop in terraform.
  - Destroy the infrastructure again.
  - Create a condition in which you can check for the VM name and if it is not provided, provide your team_name as VM name.
  - Create two variables with type map, one is common_labels and other is specific_labels and after merging those two variables, pass it to the VM instance resource's label attribute.
  - Create two different variables for network tags and after concat pass it to the VM instance resource's tags attribute

#### Create a resource to create 2 VMs using the count loop

##### Create a file with name main.tf


```hcl
#VM creation 
provider "google" {
  credentials = file("/tmp/creds.json")
  project     = "gcp-basic-305608"
  region      = "us-central1"
  zone        = "us-central1-c"
}

resource "google_compute_instance" "vm_instance" {
  count        = 2
  name         = "team_name-instance-${count.index}"
  machine_type = "f1-micro"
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
}
```

```shell
terraform apply
```

![]()

After validation, delete the resource

```shell
terraform destroy
```

###  Create a resource which will take a list as input and create Virtual Machines with those names. Hint:- for_each can be used in this

```hcl
#VM creation 
provider "google" {
  credentials = file("/tmp/creds.json")
  project     = "gcp-basic-305608"
  region      = "us-central1"
  zone        = "us-central1-c"
}

resource "google_compute_instance" "vm_instance" {
  for_each     = toset(var.instance_name)
  name         = each.value
  machine_type = "f1-micro"
  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-10"
    }
  }
  network_interface {
    network = "projects/gcp-basic-305608/global/networks/default"
    access_config {
    }
  }
}

variable "instance_name" {
  default = ["team-name-instance-1", "team-name-instance-2"]
}
```

```shell
terraform apply
```

![]()

After validation, delete the resource

```shell
terraform destroy
```

### Create a mapping between the VM instance ID and it's IP using the for loop in terraform.

```hcl
#VM creation 
provider "google" {
  credentials = file("/tmp/creds.json")
  project     = "gcp-basic-305608"
  region      = "us-central1"
  zone        = "us-central1-c"
}

resource "google_compute_instance" "vm_instance" {
  count        = 2
  name         = "team-name-instance-${count.index}"
  machine_type = "f1-micro"
  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-10"
    }
  }
  network_interface {
    network = "projects/gcp-basic-305608/global/networks/default"
    access_config {
    }
  }
}

output "instance_id_ip" {
  value = {
    for instance in google_compute_instance.vm_instance:
    instance.instance_id => instance.network_interface.0.network_ip
  }
}
```

```shell
terraform apply
```

![]()

```shell
terraform destroy
```

### Create a condition in which you can check for the VM name and if it is not provided, provide your team_name as VM name.

```hcl
#VM creation 
provider "google" {
  credentials = file("/tmp/creds.json")
  project     = "gcp-basic-305608"
  region      = "us-central1"
  zone        = "us-central1-c"
}

resource "google_compute_instance" "vm_instance" {
  name         = var.instance_name != "" ? var.instance_name : "team-name-instance"
  machine_type = "f1-micro"
  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-10"
    }
  }
  network_interface {
    network = "projects/gcp-basic-305608/global/networks/default"
    access_config {
    }
  }
}

variable "instance_name" {
  default = ""
}
```

```shell
terraform apply
```

### Create two variables with type map, one is common_labels and other is specific_labels and after merging those two variables, pass it to the VM instance resource's label attribute.

```hcl
#VM creation
provider "google" {
  credentials = file("/tmp/creds.json")
  project     = "gcp-basic-305608"
  region      = "us-central1"
  zone        = "us-central1-c"
}

resource "google_compute_instance" "vm_instance" {
  name         = var.instance_name != "" ? var.instance_name : "team-name-instance"
  machine_type = "f1-micro"
  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-10"
    }
  }
  network_interface {
    network = "projects/gcp-basic-305608/global/networks/default"
    access_config {
    }
  }
  labels = merge(var.common_labels, var.specific_labels)
}

variable "common_labels" {
  default = {
    env: "qa"
    owner: "devops"
  }
}

variable "specific_labels" {
  default = {
    qacomponent: "admin"
  }
}

variable "instance_name" {
  default = ""
}
```

```shell
terraform apply
```

### Create two different variables for network tags and after concat pass it to the VM instance resource's tags attribute

```hcl
#VM creation 
provider "google" {
  credentials = file("/tmp/creds.json")
  project     = "gcp-basic-305608"
  region      = "us-central1"
  zone        = "us-central1-c"
}

resource "google_compute_instance" "vm_instance" {
  name         = var.instance_name != "" ? var.instance_name : "team-name-instance"
  machine_type = "f1-micro"
  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-10"
    }
  }
  network_interface {
    network = "projects/gcp-basic-305608/global/networks/default"
    access_config {
    }
  }
  labels = merge(var.common_labels, var.specific_labels)
  tags = concat(var.network_tags, var.specific_network_tags)
}

variable "common_labels" {
  default = {
    env: "qa"
    owner: "devops"
  }
}

variable "specific_labels" {
  default = {
    qacomponent: "admin"
  }
}

variable "network_tags" {
  default = ["network1"]
}

variable "specific_network_tags" {
  default = ["qa"]
}

variable "instance_name" {
  default = ""
}
```

```shell
terraform apply
```

```shell
terraform destroy
```
