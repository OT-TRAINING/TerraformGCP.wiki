# Terraform Workspaces:

In this lab, We will use Terraform Workspaces to manage the Environments
  - Create a new Workspace in the existing module lab
  - Select the newly created Workspace
  - Update the "resource_name" variable with {YOUR_TEAM_NAME}-dev
  - Rollout the changes in the cloud using Terraform

## Let's Begin Now

<p> We use workspace to manage the environment. </p>

<p> To see the list of workspaces present we can use below command. </p>

```bash
terraform workspace list
```
<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab9_1.png">


#### Create a new Workspace in the existing Module lab

<p> To create the workspace we need to run below command. </p>

```bash
terraform workspace new {WorkSpaceName}
```

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab9_2.png">

#### Select the newly created Workspace

<p> To create the workspace we need to run below command. </p>

```bash
terraform workspace select {WorkSpaceName}
```

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab9_3.png">

<p> As you can see in above image * is with our new workspace that means new one is selected now. </p>

#### Update the "resource_name" Variable with {YOUR_TEAM_NAME}-dev

<p> Now we can simply update the value of resource_name variable in our main.tf file present in root directory. (Main one) </p>

<p> Simply add "-dev" in end as we did in below image for module section. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab9_4.png">

#### Rollout the changes in the cloud using Terraform

<p> Now simply run the terraform commands to apply the code. </p>

<p> After successfully completion of the job go to your GCP portal and confirm the changes. </p>

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab9_5.png">

<p> And you will see that Terraform has created new infrastructure instead of creating new one and this is the major advantage of using Terraform Workspace. </p>

<p> And if you notice in your directory structure as well then you will notice that there is one new directory has been get created with the name of "terraform.tfstate.d" and in that there are directories with name of our workspace that we have created. </p>

<p> In that specific workspace directory our tfstate file is present for that specific workspace. </p>

<p> Now can simply delete the workspace as well by running below command </p>

```bash
terraform workspace delete {workspacename}
```

<img src="https://github.com/OT-TRAINING/TerraformGCP/blob/images/test/images/lab9_6.png">

<p> Hope everything is clear till now and our lab also ends here. </p>

**HAPPY TERRAFORMING**

 
