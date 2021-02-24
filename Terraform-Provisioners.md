# Terraform Provisioners:

<p> In this lab, we will try to use different types of terraform provisioners. </p>

 - Create VM and a Firewall Resource in Terraform.
 - Add Local Exec in the resource section of VM and Write Instance IP to a file called "{YOUR_TIME_NAME}-ip.txt".
 - Destroy the infrastructure after the validation.
 - Create another resource that will use remote-exec as a previsioner and install nginx on it by these commands
 ```shell
       sudo apt-get update -y
       sudo apt-get install nginx -y
 ```

 - Create a dummy HTML file with name index.html and update the existing resource by adding another provisioner to upload your HTML file at this location "var/www/html/index.html".


## Let's Begin Now

#### Create VM and a Firewall Resource in Terraform.

<p> For this task we simply need to add code in main.tf and we are good to go by running plan and apply terraform command </p>

**Feel Free to use your old for for this and we would suggest use of DATA block for VPC so that we can using our old default VPC only**

####

<p> Now we are good to move to the next task. </p>

#### Add Local Exec in the resource section of VM and Write Instance IP to a file called "{YOUR_TIME_NAME}-ip.txt".

<p> We use local-exec block just to get values in our local system. </p>

<p> Local Exec executes the commands on your local machine running terraform. </p>

<p> And the commands are executed once the resource is created. </p>

<p> First we need to add the code in our VM resource section of local-exec </p>

```bash
provisioner "local-exec" {
    command = "echo ${google_compute_instance.vm_instance.network_interface[0].access_config[0].nat_ip} >> opstree-ip.txt"
  }
```
**This code has to be under VM section only**

<p> Full code will look like below in main.tf </p>

```bash
# Provider
provider "google" {
  credentials = file("creds.json")
  project     = "gcp-basic-305608"
  region      = "us-central1"
  zone        = "us-central1-c"
}

data "google_compute_network" "default" {
  name = "default"
}

#VM creation 
resource "google_compute_instance" "vm_instance" {
  name         = "opstree-instance"
  machine_type = "f1-micro"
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
  provisioner "local-exec" {
    command = "echo ${google_compute_instance.vm_instance.network_interface[0].access_config[0].nat_ip} >> {YOUR_TEAM_NAME}-ip.txt"
  }
}

#Firewall Creation
resource "google_compute_firewall" "default_firewall" {
  name    = "opstree-firewall"
  network = data.google_compute_network.default.name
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

<p> Now simply run all your the terraform commands and apply our infrastructure. </p>

**We have to make sure the {YOUR_TEAM_NAME}-ip.txt file is getting generated in our currect directory.**

<p> Now the another task for you is to print private ip instead of public ip using local-exec. </p>

**Please run the DESTROY command now**

#### Create another resource that will use remote-exec as a provisioner and install nginx on it by these commands

<p> For the beginning we can again use our basic old code that we used earlier to create VM and firewall. </p>

<p> In that code, Now we need to add section for remote-exec which will help us to run commands on VM that is getting created. </p>

<p> Code for remote-exec that we need to use is: </p>

```bash
  provisioner "remote-exec" {
    inline = [
      "sudo apt-get update -y",
      "sudo apt-get install -y",
    ]
  }
```
<p> And our entire main.tf should look like below: </p>

```bash
provider "google" {
  credentials = file("creds.json")
  project     = "gcp-basic-305608"
  region      = "us-central1"
  zone        = "us-central1-c"
}
resource "google_compute_firewall" "firewall-externalssh" {
  name    = "{YOUR_TEAM_NAME}-firewall"
  network = "default"
  allow {
    protocol = "tcp"
    ports    = ["22", "80"]
  }
  source_ranges = ["0.0.0.0/0"]
  target_tags   = ["externalssh"]
}
resource "google_compute_instance" "dev1" {
  name         = "{YOUR_TEAM_NAME}-instance"
  machine_type = "f1-micro"
  zone         = "us-central1-a"
  tags         = ["externalssh"]
  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-10"
    }
  }
  network_interface {
    network = "default"
    access_config {
      # Ephemeral
    }
  }
  provisioner "remote-exec" {
    connection {
      type        = "ssh"
      host        = self.network_interface[0].access_config[0].nat_ip
      user        = "{YOUR_USER_NAME}"
      timeout     = "500s"
      private_key = "${file("~/.ssh/id_rsa")}"
    }
    inline = [
      "sudo apt-get update -y",
      "sudo apt-get install nginx -y"
    ]
  }
  # Ensure firewall rule is provisioned before server, so that SSH doesn't fail.
  depends_on = ["google_compute_firewall.firewall-externalssh"]
  service_account {
    scopes = ["compute-ro"]
  }
  metadata = {
    ssh-keys = "opstree:${file("~/.ssh/id_rsa.pub")}"
  }
}
```

<p> Now we are good to run all terraform commands </p>

<p> Just to confirm if our remote-exec worked fine we can simply hit public ip on internet and it should open Nginx Home Page. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab6_1.png">


#### Create a dummy HTML file with name index.html and update the existing resource by adding another provisioner to upload your HTML file at this location "var/www/html/index.html".

<p> Lets create one "index.html" file where we can put anything we want </p>

```bash
<html>
    <body>
        Name of my team is OPSTREE
    </body>
</html>
```

<p> And now we can move this file to our remote host using File Provisioner </p>

<p> We can add the file provisoner block in main.tf file </p>

```bash
  provisioner "file" {
    source      = "./index.html"
    destination = "~/index.html"
    connection {
      type        = "ssh"
      host        = self.network_interface[0].access_config[0].nat_ip
      user        = "opstree"
      timeout     = "500s"
      private_key = "${file("~/.ssh/id_rsa")}"
    }
  }
```

<p> Full code will look like below in main.tf file </p>

```bash
provider "google" {
  credentials = file("creds.json")
  project     = "gcp-basic-305608"
  region      = "us-central1"
  zone        = var.zone_name
}

resource "google_compute_firewall" "firewall-externalssh" {
  name    = "firewall-externalssh1"
  network = "default"
  allow {
    protocol = "tcp"
    ports    = ["22", "80"]
  }
  source_ranges = ["0.0.0.0/0"]
  target_tags   = ["externalssh"]
}
resource "google_compute_instance" "dev1" {
  name         = "opstree-instance"
  machine_type = "f1-micro"
  zone         = "us-central1-a"
  tags         = ["externalssh"]
  boot_disk {
    initialize_params {
      image = "debian-cloud/debian-10"
    }
  }
  network_interface {
    network = "default"
    access_config {
      # Ephemeral
    }
  }
  provisioner "remote-exec" {
    connection {
      type        = "ssh"
      host        = self.network_interface[0].access_config[0].nat_ip
      user        = "opstree"
      timeout     = "500s"
      private_key = "${file("~/.ssh/id_rsa")}"
    }
    inline = [
      "sudo apt-get update -y",
      "sudo apt-get install nginx -y"
    ]
  }
  provisioner "file" {
    source      = "./index.html"
    destination = "~/index.html"
    connection {
      type        = "ssh"
      host        = self.network_interface[0].access_config[0].nat_ip
      user        = "opstree"
      timeout     = "500s"
      private_key = "${file("~/.ssh/id_rsa")}"
    }
  }
  provisioner "remote-exec" {
    connection {
      type        = "ssh"
      host        = self.network_interface[0].access_config[0].nat_ip
      user        = "opstree"
      timeout     = "500s"
      private_key = "${file("~/.ssh/id_rsa")}"
    }
    inline = [
      "sudo mv ~/index.html /var/www/html/index.html",
      "sudo systemctl restart nginx"
    ]
  }
  # Ensure firewall rule is provisioned before server, so that SSH doesn't fail.
  depends_on = ["google_compute_firewall.firewall-externalssh"]
  service_account {
    scopes = ["compute-ro"]
  }
  metadata = {
    ssh-keys = "opstree:${file("~/.ssh/id_rsa.pub")}"
  }
}
```

**We are good to run all terraform commands now.**

<p> After completing the activity and can review if our nginx home page is getting open that we sent to remote server </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab6_2.png">



