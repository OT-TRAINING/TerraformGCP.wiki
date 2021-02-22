### Introduction to Terraform:

Step1: Download the ZIP file of Terraform
> Go to the below mentioed link to download terraform latest version:
```bash
https://www.terraform.io/downloads.html
```
> As we need specific version of Terraform so we can find it from below link:
```bash
https://releases.hashicorp.com/terraform/
```
In above link we can see all the released versions of Terraform.

Now we can download 0.12 verison by clicking on the specific link.

Step2: Unzip the downloaded file
```bash
unzip terraform_0.12.0_linux_amd64.zip
```

Step3: Move the terraform binary to the correct path
```bash
mv terraform /usr/local/bin/
```

Step4: Check Terraform version by running below command:
```bash
terraform --version
```
>It should be `Terraform v0.12.0`.