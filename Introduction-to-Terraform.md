# Introduction to Terraform:

<p> In this lab we will be covering below points: </p>

* Download and install terraform on your system, the version should be 0.12
* Verify the version by terraform cli
* Fork the repository in your system and create 2 Jenkins pipeline for creation and deletion of a single VM.

### Preliminary

* Please work in a group

* We will let a fun service decide your Team Name: http://creativityforyou.com/combomaker.html

* Provide name of your team to the instructor so that he can map members of the team to the team. 

<p align="center">
<img height="300" img src="https://www.acesdv.org/wp-content/uploads/2018/06/Its-time..png">
</p>

**Step1:** Download the ZIP file of Terraform
> Go to the below mentioed link to download terraform latest version:
* [For Latest Version](https://www.terraform.io/downloads.html)

> As we need specific version of Terraform so we can find it from below link:
* [For Specific Version](https://releases.hashicorp.com/terraform/)

#### Note: From above link we can see all the released versions of Terraform.

> Now we can download 0.12 verison by clicking on the specific link.

**Step2:** Unzip the downloaded file
```bash
unzip terraform_0.12.0_linux_amd64.zip
```
<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_2.png">

**Step3:** Move the terraform binary to the correct path
```bash
mv terraform /usr/local/bin/
```

**Step4:** Check Terraform version by running below command:
```bash
terraform --version
```
>It should be `Terraform v0.12.0`.

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_3.png">

#### As we are done with Terraform setup, Now we are good to move with next step:
**Step5:** Fork the repository in your system and create 2 Jenkins pipeline for creation and deletion of a single VM.

> We already have setup one repository for us where we can get the terraform code to setup VM.


* [Repo Link](https://github.com/OT-TRAINING/TerraformGCP/tree/abhishek)

> Now we need to create two jobs to create and delete the infrastructure using Jenkins.

<p> First go to the below URL to open the Jenkins </p>


* [Jenkins Link](http://jenkins.mygurukulam.org:8080/job/terraform/)

> Now we need to create new pipeline jobs with the name of our teams and use the below code:

<p> To create job, We need to create multiple steps: 


* First click on `"New Item"` from left side

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_4_1.png">


* Now mention the Job_Name what you want to give and choose the type as PIPELINE and click OK. (We suggest the job name as {YOURTEAMNAME}-buildInfra)
<p> It will take you to the job configuration area. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_4_2.png">


* Now go to the bottom, And enter the below mentioned code in PIPELINE section.

```bash
pipeline {
    agent any
    parameters {
        string(name: 'resource', defaultValue: '', description: 'For resource name')
    }
    stages {
        stage('GIT Checkout') {
            steps {
                checkout([$class: 'GitSCM', branches: [[name: '*/abhishek']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[url: 'https://github.com/OT-TRAINING/TerraformGCP']]])
            }
        }
        stage('Initialize Terraform Code') {
            steps {
                sh 'terraform init'
            }
        }
        stage('Validate Terraform Code') {
            steps {
                sh 'terraform validate'
            }
        }
        stage('Plan Terraform Code') {
            steps {
                sh "terraform plan -var='resource_name=${params.resource}' -out myplan"
            }
        }
        stage('Apply Terraform Code') {
            steps {
                sh 'terraform apply --auto-approve myplan'
            }
        }
    }
}
```
<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_4_3.png">


* Now Click on Apply and Save buttons.

<p> As of now we have created the job </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_4_4.png">


* Now click on "Build" button to build the job.
<p> It is ok if job fails as this is expected. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_4_5.png">


* Now refresh the page and you will see that "Build With Parameters" button instead of "Build". Click on that.

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_4_5.png">


* Enter the value of parameter. (We suggest you to enter {YOUR_TEAM_NAME} here.

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_4_6.png">


* Click on Build and Job should end fine this time.

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_4_7.png">


* Now Check on GCP portal and one VM should get created with the name of {YOUR_TEAM_NAME}-instance.

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_4_8.png">


**As our infra is created successfully, Now it is time to remove it properly.**

<p> Now similarly, create another pipeline job to destroy the created infrastructure using below code </p>

```bash
pipeline {
    agent any
    parameters {
        string(name: 'resource', defaultValue: '', description: 'For resource name')
    }
    stages {
        stage('GIT Checkout') {
            steps {
                checkout([$class: 'GitSCM', branches: [[name: '*/abhishek']], doGenerateSubmoduleConfigurations: false, extensions: [], submoduleCfg: [], userRemoteConfigs: [[url: 'https://github.com/OT-TRAINING/TerraformGCP']]])
            }
        }
        stage('Initialize Terraform Code') {
            steps {
                sh 'terraform init'
            }
        }
        stage('Destroy Terraform Code') {
            steps {
                sh "terraform destroy -var='resource_name=${params.resource}' --auto-approve"
            }
        }
    }
}
```

**Follow all the above steps to create this job.**

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_4_9.png">

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_4_10.png">


* Run the job by clicking on "Build with Parameter" and make sure to give the exact value that you provided for last job i.e. YOUR_TEAM_NAME. 

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_4_11.png">


* After running this job you would be able to see the VM previously created will get destroyed.

<p> You can confirm this after visiting GCP portal.

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/abhishek/images/lab2_4_12.png">
