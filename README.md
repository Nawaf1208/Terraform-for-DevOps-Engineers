# Terraform-for-DevOps-Engineers

![Terraform](https://img.shields.io/badge/terraform-%235835CC.svg?style=for-the-badge&logo=terraform&logoColor=white)

![](Terraform.png)  

## Exercises

## Terraform 101

<details>
<summary><b><i>1.Learn how to use and run Terraform basic commands

- Create a directory called "my_first_run"
- Inside the directory create a file called "main.tf" with the following content
  ```Terraform
  resource "local_file" "mario_local_file" {
    content  = "It's a me, Mario!"
    filename = "/tmp/who_is_it.txt"
  }
  ```
- Run `terraform init`. What did it do?
- Run `terraform plan`. What Terraform is going to perform?
- Finally, run `terraform apply` and verify the file was created

</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
# Create a directory
mkdir my_first_run && cd my_first_run

# Create the file 'main.tf'
cat << EOT >>  main.tf
resource "local_file" "mario_local_file" {
    content  = "It's a me, Mario!"
    filename = "/tmp/who_is_it.txt"
}
EOT

# Run 'terraform init'
terraform init
# Running 'ls -la' you'll it created '.terraform' and '.terraform.lock.hcl'
# In addition, it initialized (downloaded and installed) the relevant provider plugins. In this case, the "hashicorp/local"

# Run 'terraform plan'
terraform plan
# It shows what Terraform is going to perform once you'll run 'terraform apply'

<< terraform_plan_output
Terraform will perform the following actions:

  # local_file.mario_local_file will be created
  + resource "local_file" "mario_local_file" {
      + content              = "It's a me, Mario!"
      + directory_permission = "0777"
      + file_permission      = "0777"
      + filename             = "/tmp/who_is_it.txt"
      + id                   = (known after apply)
    }

Plan: 1 to add, 0 to change, 0 to destroy.
terraform_plan_output

# Apply main.tf (it's better to run without -auto-approve if you are new to Terraform)
terraform apply -auto-approve

ls /tmp/who_is_it.txt
# /tmp/who_is_it.txt
```

</details>

## AWS

<details>
<summary><b><i>2.Launch EC2 instance

- Write Terraform configuration for launching an EC2 instance
- Run the commands to apply the configuration and create the EC2 instance
- What happens if you run again `terraform apply`?
- Destroy the instance you've created with Terraform

</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
mkdir exercise

cat << EOT >> main.tf
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.16"
    }
  }

  required_version = ">= 1.2.0"
}

provider "aws" {
  region  = "us-west-2"
}

resource "aws_instance" "app_server" {
  ami           = "ami-830c94e3"
  instance_type = "t2.micro"

  tags = {
    Name = "ExampleAppServerInstance"
  }
}
EOT

terraform init
terraform validate
terraform plan

# You should see this line at the end: Plan: 1 to add, 0 to change, 0 to destroy

terraform apply -auto-approve

# You should see the following output:
# aws_instance.app_server: Creation complete after 49s [id=i-004651a9d4427d236

# Running 'terraform apply' again won't change anything as
# Terraform will compare actual infrastructure to your
# configuration and won't find any difference. You should see the following line:
# Apply complete! Resources: 0 added, 0 changed, 0 destroyed.

# Remove instance
terraform destroy -auto-approve

# Destroy complete! Resources: 1 destroyed.
```

</details>

<details>
<summary><b><i>3.Rename S3 Bucket

- An existing S3 bucket tracked by Terraform. If you don't have it, you can use the following block and run `terraform apply`:
  ```Terraform
  resource "aws_s3_bucket" "some_bucket" {
      bucket = "some-old-bucket"
  }
  ```
- Rename an existing S3 bucket and make sure it's still tracked by Terraform

</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
# A bucket name is immutable in AWS so we'll have to create a new bucket
aws s3 mb s3://some-new-bucket-123

# Sync old bucket to new bucket
aws s3 sync s3://some-old-bucket s3://some-new-bucket-123

# Option 1 (remove and import)

## Remove the old bucket from Terraform's state
terraform state rm aws_s3_bucket.some_bucket

## Import new bucket to Terraform's state
terraform import aws_s3_bucket.some_bucket some-new-bucket-123

: '
aws_s3_bucket.some_bucket: Refreshing state... [id=some-new-bucket-123]

Import successful!
The resources that were imported are shown above. These resources are now in
your Terraform state and will henceforth be managed by Terraform.
'

# Option 2 (move)

## Move the old bucket from Terraform's state to the new one
terraform state mv aws_s3_bucket.some_bucket some-new-bucket-123

: '
Move "aws_s3_bucket.some_bucket" to "aws_s3_bucket.some-new-bucket-123"
Successfully moved 1 object(s).
'

# Modify Terraform file

# Modify the Terraform definition to include the new name
# resource "aws_s3_bucket" "some_bucket" {
#    bucket = "some-new-bucket-123"
# }

# Remove old bucket
aws s3 rm s3://some-old-bucket --recursive
aws s3 rb s3://some-old-bucket
```

</details>

<details>
<summary><b><i>4.Creating Custom VPC and Subnets with Terraform

- Create a custom VPC with a specified CIDR block. For example, you can use `10.0.0.0/16`.
- Create two subnets within the VPC, each with a different CIDR block. For example, you can use `10.0.0.0/20` for the first subnet and `10.0.16.0/20` for the second subnet.
- Both subnets should be in different availability zones to ensure high availability.
- Ensure that the VPC and subnets are tracked by Terraform.

</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
# Create a directory for the Terraform configuration
mkdir vpc_subnet_creation && cd vpc_subnet_creation
```

```Terraform
# Create the main.tf file with the VPC and subnets configuration
touch main.tf
```

```Terraform
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
}

provider "aws" {
  region = "your-region" # e.g., ap-south-1
}

resource "aws_vpc" "my_custom_vpc" {
  cidr_block = "10.0.0.0/16"
  tags = {
    Name = "my_custom_vpc_made_with_terraform"
  }
}

resource "aws_subnet" "Subnet_A" {
  cidr_block       = "10.0.0.0/20"
  vpc_id            = aws_vpc.my_custom_vpc.id
  availability_zone = "your-availability-zone-a" # e.g., ap-south-1a
  tags = {
    "Name" = "Subnet A"
  }
}
resource "aws_subnet" "Subnet_B" {
  cidr_block       = "10.0.16.0/20"
  vpc_id            = aws_vpc.my_custom_vpc.id
  availability_zone = "your-availability-zone-b" # e.g., ap-south-1b
  tags = {
    "Name" = "Subnet B"
  }
}
```

```Terraform
# Initialize Terraform to download the AWS provider
terraform init
```

```Terraform
# Apply the Terraform configuration to create the VPC and subnets
terraform apply -auto-approve
```

</details>

## Questions

## Terraform 101

<details>
<summary><b><i>5.What is Terraform?</i></b></summary>

$\color{green}{\text{Answer}}$

HashiCorp Terraform is an infrastructure as code tool that lets you define both cloud and on-prem resources in human-readable configuration files that you can version, reuse, and share. You can then use a consistent workflow to provision and manage all of your infrastructure throughout its lifecycle. 

Terraform can manage low-level components like compute, storage, and networking resources, as well as high-level components like DNS entries and SaaS features.

</details>

<details>
<summary><b><i>6.What are the advantages in using Terraform or IaC in general?</i></b></summary>

$\color{green}{\text{Answer}}$

- Full automation: In the past, resource creation, modification and removal were handled manually or by using a set of tooling. With Terraform or other IaC technologies, you manage the full lifecycle in an automated fashion.

- Modular and Reusable: Code that you write for certain purposes can be used and assembled in different ways. You can write code to create resources on a public cloud and it can be shared with other teams who can also use it in their account on the same (or different) cloud>

- Improved testing: Concepts like CI can be easily applied on IaC based projects and code snippets. This allow you to test and verify operations beforehand.

</details>

<details>
<summary><b><i>7.What is one reason why manual processes can be helpful?</i></b></summary>

$\color{green}{\text{Answer}}$

For learning a platform when first starting out

</details>

<details>
<summary><b><i>8.Why is it advisable to avoid using manual processes when creating infrastructure at scale?</i></b></summary>

$\color{green}{\text{Answer}}$

Manual processes for creating infrastructure are slow because they require human intervention for each step, which delays deployment. They are error-prone since manual configuration increases the risk of mistakes and inconsistencies. Additionally, these processes are not easily repeatable, making it difficult to ensure the same infrastructure setup across different environments—unlike Infrastructure as Code (IaC), which automates and standardizes deployments.

</details>

<details>
<summary><b><i>9.What are some of Terraform features?</i></b></summary>

$\color{green}{\text{Answer}}$

- Declarative: Terraform uses the declarative approach (rather than the procedural one) in order to define end-status of the resources

- No agents: as opposed to other technologies (e.g. Puppet) where you use a model of agent and server, with Terraform you use the different APIs (of clouds, services, etc.) to perform the operations

- Community: Terraform has strong community who constantly publishes modules and fixes when needed. This ensures there is good modules maintenance and users can get support quite quickly at any point

</details>

<details>
<summary><b><i>10.What language does Terraform uses?</i></b></summary>

$\color{green}{\text{Answer}}$

A DSL called "HCL" (Hashicorp Configuration Language). A declarative language for defining infrastructure.

</details>

<details>
<summary><b><i>11.What's a typical Terraform workflow?</i></b></summary>

$\color{green}{\text{Answer}}$

- Write Terraform definitions: `.tf` files written in HCL that described the desired infrastructure state (and run `terraform init` at the very beginning)

- Review: With command such as `terraform plan` you can get a glance at what Terraform will perform with the written definitions

- Apply definitions: With the command `terraform apply` Terraform will apply the given definitions, by adding, modifying or removing the resources

This is a manual process. Most of the time this is automated so user submits a PR/MR to propose terraform changes, there is a process to test these changes and once merged they are applied (`terraform apply`).

</details>

<details>
<summary><b><i>12.What are some use cases for using Terraform?</i></b></summary>

$\color{green}{\text{Answer}}$

- Infra provisioning and management: You need to automated or code your infra so you are able to test it easily, apply it and make any changes necessary.

- Multi-cloud environment: You manage infrastructure on different clouds, but looking for a consistent way to do it across the clouds

- Consistent environments: You manage environments such as test, production, staging and looking for a way to have them consistent so any modification in one of them, applies to other environments as well

</details>

<details>
<summary><b><i>13.What's the difference between Terraform and technologies such as Ansible, Puppet, Chef, etc.</i></b></summary>

$\color{green}{\text{Answer}}$

Terraform is considered to be an IaC technology. It's used for provisioning resources, for managing infrastructure on different platforms.

Ansible, Puppet and Chef are Configuration Management technologies. They are used once there is an instance running and you would like to apply some configuration on it like installing an application, applying security policy, etc.

To be clear, CM tools can be used to provision resources so in the end goal of having infrastructure, both Terraform and something like Ansible, can achieve the same result. The difference is in the how. Ansible doesn't saves the state of resources, it doesn't know how many instances there are in your environment as opposed to Terraform. At the same time while Terraform can perform configuration management tasks, it has less modules support for that specific goal and it doesn't track the task execution state as Ansible. The differences are there and it's most of the time recommended to mix the technologies, so Terraform used for managing infrastructure and CM technologies used for configuration on top of that infrastructure.

</details>

## Terraform Hands-On Basics

<details>
<summary><b><i>14.Explain the following block of Terraform code

```Terraform
resource "aws_instance" "some-instance" {
  ami           = "ami-201720221991yay"
  instance_type = "t2.micro
}
```

</i></b></summary>

$\color{green}{\text{Answer}}$

It's a resource of type `aws_instance` used to provision an instance. The name of the resource (NOT INSTANCE) is `some-instance`.

The instance itself will be provisioned with type `t2.micro` and using an image of the AMI `ami-201720221991yay`.

</details>

<details>
<summary><b><i>15.What do you do next after writing the following in main.tf file?

```Terraform
resource "aws_instance" "some-instance" {
  ami           = "ami-201720221991yay"
  instance_type = "t2.micro
}
```

</i></b></summary>

$\color{green}{\text{Answer}}$

Run `terraform init`. This will scan the code in the directory to figure out which providers are used (in this case AWS provider) and will download them.

</details>

<details>
<summary><b><i>16.You've executed `terraform init` and now you would like to move forward to creating the resources but you have concerns and would like to make be 100% sure on what you are going to execute. What should you be doing?</i></b></summary>

$\color{green}{\text{Answer}}$

Execute `terraform plan`. That will provide a detailed information on what Terraform will do once you apply the changes.

</details>

<details>
<summary><b><i>17.You've downloaded the providers, seen the what Terraform will do (with terraform plan) and you are ready to actually apply the changes. What should you do next?</i></b></summary>

$\color{green}{\text{Answer}}$

Run `terraform apply`. That will apply the changes described in your `.tf` files.

</details>

<details>
<summary><b><i>18.Explain the meaning of the following strings that seen at the beginning of each line When you run `terraform apply`

- `+`
- `-`
- `-/+`

</i></b></summary>

$\color{green}{\text{Answer}}$

- `+` - The resource or attribute is going to be added
- `-` - the resource or attribute is going to be removed
- `-/+` - the resource or attribute is going to be replaced

</details>

<details>
<summary><b><i>19.How to cleanup Terraform resources? Why the user should be careful doing so?</i></b></summary>

$\color{green}{\text{Answer}}$

`terraform destroy` will cleanup all the resources tracked by Terraform.

A user should be careful with this command because there is no way to revert it. Sure, you can always run again "apply" but that can take time, generates completely new resources, etc.

</details>

## Dependencies

<details>
<summary><b><i>20.Sometimes you need to reference some resources in the same or separate .tf file. Why and how it's done?</i></b></summary>

$\color{green}{\text{Answer}}$

Because resources are sometimes connected or need to be connected. For example, you create an AWS instance with `aws_instance` resource but, at the same time you would like also to allow some traffic to it (because by default traffic is not allowed). For that you'll create a `aws_security_group` resource and then, in your `aws_instance` resource, you'll reference it.

```Terraform
resource "aws_instance" "some-instance" {

  ami           = "some-ami"
  instance_type = "t2.micro"
  vpc_security_group_ids = [aws_security_group.instance.id]

}
```

</details>

<details>
<summary><b><i>21.Does it matter in which order Terraform creates resources?</i></b></summary>

$\color{green}{\text{Answer}}$

Yes, when there is a dependency between different Terraform resources, you want the resources to be created in the right order and this is exactly what Terraform does.

To make it ever more clear, if you have a resource X that references the ID of resource Y, it doesn't makes sense to create first resource X because it won't have any ID to get from a resource that wasn't created yet.

</details>

<details>
<summary><b><i>22.Is there a way to print/see the dependencies between the different resources?</i></b></summary>

$\color{green}{\text{Answer}}$

Yes, with `terraform graph`

The output is in DOT - A graph description language.

</details>

## Providers

<details>
<summary><b><i>23.Explain what is a "provider".</i></b></summary>

$\color{green}{\text{Answer}}$

Terraform relies on plugins called "providers" to interact with cloud providers, SaaS providers, and other APIs...Each provider adds a set of resource types and/or data sources that Terraform can manage. Every resource type is implemented by a provider; without providers, Terraform can't manage any kind of infrastructure.

</details>

<details>
<summary><b><i>24.Where can you find publicly available providers?</i></b></summary>

$\color{green}{\text{Answer}}$

In the "Terraform Registry" website.

</details>

<details>
<summary><b><i>25.What are the names of the providers in this case?

```Terraform  
terraform {
    required_providers {
      aws = {
        source  = "hashicorp/aws"
      }
      azurerm = {
        source  = "hashicorp/azurerm"
        version = "~> 3.0.2"
      }
    }
  }
```

</i></b></summary>

$\color{green}{\text{Answer}}$

azurerm and aws

</details>

<details>
<summary><b><i>26.How to install a provider?</i></b></summary>

$\color{green}{\text{Answer}}$

You write a provider block like the following one and run `terraform init`

```Terraform
provider "aws" {
  region = "us-west-1"
}
```

</details>

<details>
<summary><b><i>27.True or False? Applying the following Terraform configuration will fail since no source or version specific for 'aws' provider.

```Terraform
terraform {
    required_providers {
      aws = {}
    }
  }
```

</i></b></summary>

$\color{green}{\text{Answer}}$

False. It will look for "aws" provider in the public Terraform registry and will take the latest version.

</details>

<details>
<summary><b><i>28.Write a configuration of a Terraform provider.</i></b></summary>

$\color{green}{\text{Answer}}$

AWS is one of the most popular providers in Terraform. Here is an example of how to configure it to use one specific region and specifying a specific version of the provider

```Terraform
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 3.0"
    }
  }
}

# Configure the AWS Provider
provider "aws" {
  region = "us-west-2"
}
```

</details>

<details>
<summary><b><i>29.Where Terraform installs providers from by default?</i></b></summary>

$\color{green}{\text{Answer}}$

By default Terraform providers are installed from Terraform Registry

</details>

<details>
<summary><b><i>30.What is the Terraform Registry?</i></b></summary>

$\color{green}{\text{Answer}}$

The Terraform Registry provides a centralized location for official and community-managed providers and modules.

</details>

<details>
<summary><b><i>31.Where providers are downloaded to?</i></b></summary>

$\color{green}{\text{Answer}}$

`.terraform` directory.

</details>

<details>
<summary><b><i>32.Describe in high level what happens behind the scenes when you run terraform init on on the following Terraform configuration

```Terraform
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 3.0"
    }
  }
}
```

</i></b></summary>

$\color{green}{\text{Answer}}$

1. Terraform checks if there is an aws provider in this address: registry.terraform.io/hashicorp/aws
2. Installs latest version of aws provider (assuming the URL exists and valid)

</details>

<details>
<summary><b><i>33.True or False? You can install providers only from hashicorp.</i></b></summary>

$\color{green}{\text{Answer}}$

False. You can specify any provider from any URL, not only those from hashicorp.

</details>

## Variables

### Input Variables

<details>
<summary><b><i>34.What are input variables good for in Terraform?</i></b></summary>

$\color{green}{\text{Answer}}$

Variables allow you define piece of data in one location instead of repeating the hardcoded value of it in multiple different locations. Then when you need to modify the variable's value, you do it in one location instead of changing each one of the hardcoded values.

</details>

<details>
<summary><b><i>35.What type of input variables are supported in Terraform?</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
string
number
bool
list(<TYPE>)
set(<TYPE>)
map(<TYPE>)
object({<ATTR_NAME> = <TYPE>, ... })
tuple([<TYPE>, ...])
```

</details>

<details>
<summary><b><i>36.What's the default input variable type in Terraform?</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
any
```

</details>

<details>
<summary><b><i>37.What ways are there to pass values for input variables?</i></b></summary>

$\color{green}{\text{Answer}}$

- Using `-var` option in the CLI
- Using a file by using the `-var-file` option in the CLI
- Environment variable that starts with `TF_VAR_<VAR_NAME>`

</details>

<details>
<summary><b><i>38.How to reference a variable?</i></b></summary>

$\color{green}{\text{Answer}}$

Using the syntax `var.<VAR_NAME>`

</details>

<details>
<summary><b><i>39.You are configuring a variable for your Terraform configuration. Which arguments are required when configuring a `variable` block? 
  
1. `type` and `description`
2. There are no required arguments
3. `type`
4. `type`, `description` and `default`

</i></b></summary>

$\color{green}{\text{Answer}}$

2. There are no required arguments

In Terraform, when declaring a variable block, there are no mandatory arguments. You can create a variable with an empty block like:

variable "example" {}

While `type`, `description`, and `default` are commonly used, they're all optional. The `type` argument helps with validation, `description` documents the variable's purpose, and `default` provides a fallback value if none is specified.

</details>

<details>
<summary><b><i>40.What is the effect of setting variable as "sensitive"?</i></b></summary>

$\color{green}{\text{Answer}}$

It doesn't show its value when you run `terraform apply` or `terraform plan` but eventually it's still recorded in the state file.

</details>

<details>
<summary><b><i>41.True or False? If an expression's result depends on a sensitive variable, it will be treated as sensitive as well.</i></b></summary>

$\color{green}{\text{Answer}}$

True

</details>

<details>
<summary><b><i>42.The same variable is defined in the following places:

- The file terraform.tfvars
- Environment variable
- Using -var or -var-file

According to variable precedence, which source will be used first?

</i></b></summary>

$\color{green}{\text{Answer}}$

Terraform loads variables in the following order, with later sources taking precedence over earlier ones:

- Environment variable
- The file `terraform.tfvars`
- Using `-var` or `-var-file`

</details>

<details>
<summary><b><i>43.Whenever you run terraform apply, it prompts to enter a value for a given variable. How to avoid being prompted?</i></b></summary>

$\color{green}{\text{Answer}}$

While removing the variable is theoretically a correct answer, it will probably fail the execution.

You can use something like the `-var` option to provide the value and avoid being prompted to insert a value. Another option is to run `export TF_VAR_<VAR_NAME>=<VALUE>`.

</details>

### Output Variables

<details>
<summary><b><i>44.What are output variables? Why do we need them?</i></b></summary>

$\color{green}{\text{Answer}}$

Output variable allow you to display/print certain piece of data as part of Terraform execution.

The most common use case for it is probably to print the IP address of an instance. Imagine you provision an instance and you would like to know what the IP address to connect to it. Instead of looking for it for the console/OS, you can use the output variable and print that piece of information to the screen

</details>

<details>
<summary><b><i>45.Explain the "sensitive" parameter of output variable.</i></b></summary>

$\color{green}{\text{Answer}}$

When set to "true", Terraform will avoid logging output variable's data. The use case for it is sensitive data such as password or private keys.

</details>

<details>
<summary><b><i>46.Explain the "depends" parameter of output variable.</i></b></summary>

$\color{green}{\text{Answer}}$

It is used to set explicitly dependency between the output variable and any other resource. Use case: some piece of information is available only once another resource is ready.

</details>

### Locals 

<details>
<summary><b><i>47.What are locals?</i></b></summary>

$\color{green}{\text{Answer}}$

Similarly to variables they serve as placeholders for data and values. Differently from variables, users can't override them by passing different values.

</details>

<details>
<summary><b><i>48.What's the use case for using locals?</i></b></summary>

$\color{green}{\text{Answer}}$

You have multiple hardcoded values that repeat themselves in different sections, but at the same time you don't want to expose them as in, allow users to override values.

</details>

### Variables Hands-On

<details>
<summary><b><i>49.Demonstrate input variable definition with type, description and default parameters.</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
variable "app_id" {
  type        = string
  description = "The id of application"
  default     = "some_value"
}
```

</details>

<details>
<summary><b><i>50.How to define an input variable which is an object with attributes "model" (string), "color" (string), "year" (number)?</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
variable "car_model" {
  description = "Car model object"
  type        = object({
    model   = string
    color   = string
    year    = number
  })
}
```

</details>

<details>
<summary><b><i>51.How to reference variables?</i></b></summary>

$\color{green}{\text{Answer}}$

Variable are referenced with var.VARIABLE_NAME syntax.

vars.tf:

```Terraform
variable "memory" {
  type = string
  default "8192"
}

variable "cpu" {
  type = string
  default = "4"
}
```

main.tf:

```Terraform
resource "libvirt_domain" "vm1" {
   name = "vm1"
   memory = var.memory
   cpu = var.cpu
}
```

</details>

<details>
<summary><b><i>52.How to reference variable from inside of string literal? How that type of expression is called?</i></b></summary>

$\color{green}{\text{Answer}}$

Using the syntax: `${var.VAR_NAME}`. It's called `interpolation`.

```Terraform
user_data = <<-EOF
            This is some fabulos string
            It demonstrates how to use interpolation
            Yes, it's truly ${var.awesome_or_meh}
            EOF
```

</details>

<details>
<summary><b><i>53.How can list all outputs without applying Terraform changes?</i></b></summary>

$\color{green}{\text{Answer}}$

`terraform output` will list all outputs without applying any changes

</details>

<details>
<summary><b><i>54.Can you see the output of specific variable without applying terrafom changes?</i></b></summary>

$\color{green}{\text{Answer}}$

Yes, with `terraform output <OUTPUT_VAR>`.

</details>

<details>
<summary><b><i>55.Demonstrate how to define locals.</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
locals {
  x = 2
  y = "o"
  z = 2.2
}
```

</details>

<details>
<summary><b><i>56.Demonstrate how to use a local.</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
locals {
  x = 2
}
```

then to use it, you have to use something like this: `local.x`

</details>

## Data Sources

<details>
<summary><b><i>57.Explain data sources in Terraform</i></b></summary>

$\color{green}{\text{Answer}}$

- Data sources used to get data from providers or in general from external resources to Terraform (e.g. public clouds like AWS, GCP, Azure).
- Data sources used for reading. They are not modifying or creating anything
- Many providers expose multiple data sources

</details>

<details>
<summary><b><i>58.Demonstrate how to use data sources</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
data "aws_vpc" "default {
  default = true
}
```

</details>

<details>
<summary><b><i>59.How to get data out of a data source?</i></b></summary>

$\color{green}{\text{Answer}}$

The general syntax is `data.<PROVIDER_AND_TYPE>.<NAME>.<ATTRIBUTE>`

So if you defined the following data source

```Terraform
data "aws_vpc" "default {
  default = true
}
```

You can retrieve the ID attribute this way: `data.aws_vpc.default.id`

</details>

<details>
<summary><b><i>60.Is there such a thing as combining data sources? What would be the use case?</i></b></summary>

$\color{green}{\text{Answer}}$

Yes, you can define a data source while using another data source as a filter for example.

Let's say we want to get AWS subnets but only from our default VPC:

```Terraform
data "aws_subnets" "default" {
  filter {
    name   = "vpc-id"
    values = [data.aws_vpc.default.id]
  }
}
```

</details>

## Lifecycle

<details>
<summary><b><i>61.When you update a resource, how it works?</i></b></summary>

$\color{green}{\text{Answer}}$

By default the current resource is deleted, a new one is created and any references pointing the old resource are updated to point the new resource

</details>

<details>
<summary><b><i>62.Is it possible to modify the default lifecycle? How? Why?</i></b></summary>

$\color{green}{\text{Answer}}$

Yes, it's possible. There are different lifecycles one can choose from. For example "create_before_destroy" which inverts the order and first creates the new resource, updates all the references from old resource to the new resource and then removes the old resource.

How to use it:

```Terraform
lifecycle {
  create_before_destroy = true
}
```

Why to use it in the first place: you might have resources that have dependency where they dependency itself is immutable (= you can't modify it hence you have to create a new one), in such case the default lifecycle won't work because you won't be able to remove the resource that has the dependency as it still references an old resource. AWS ASG + launch configurations is a good example of such use case.

</details>

<details>
<summary><b><i>63.You've deployed a virtual machine with Terraform and you would like to pass data to it (or execute some commands). Which concept of Terraform would you use?</i></b></summary>

$\color{green}{\text{Answer}}$

[Provisioners](https://www.terraform.io/docs/language/resources/provisioners)

</details>

## Provisioners

<details>
<summary><b><i>64.What are "Provisioners"? What they are used for?</i></b></summary>

$\color{green}{\text{Answer}}$

Provisioners can be described as plugin to use with Terraform, usually focusing on the aspect of service configuration and make it operational.

Few example of provisioners:

- Run configuration management on a provisioned instance using technology like Ansible, Chef or Puppet.
- Copying files
- Executing remote scripts

</details>

<details>
<summary><b><i>65.Why is it often recommended to use provisioners as last resort?</i></b></summary>

$\color{green}{\text{Answer}}$

Since a provisioner can run a variety of actions, it's not always feasible to plan and understand what will happen when running a certain provisioner. For this reason, it's usually recommended to use Terraform built-in option, whenever's possible.

</details>

<details>
<summary><b><i>66.What is `local-exec` and `remote-exec` in the context of provisioners?</i></b></summary>

$\color{green}{\text{Answer}}$

`local-exec` provisioners run commands on the machine where Terraform is executed, while `remote-exec` provisioners run commands on the remote resource.

</details>

<details>
<summary><b><i>67.What is a "tainted resource"?</i></b></summary>

$\color{green}{\text{Answer}}$

It's a resource which was successfully created but failed during provisioning. Terraform will fail and mark this resource as "tainted".

</details>

<details>
<summary><b><i>68.What `terraform taint` does?</i></b></summary>

$\color{green}{\text{Answer}}$

`terraform taint resource.id` manually marks the resource as tainted in the state file. So when you run `terraform apply` the next time, the resource will be destroyed and recreated.

</details>

<details>
<summary><b><i>69.What is a data source? In what scenarios for example would need to use it?</i></b></summary>

$\color{green}{\text{Answer}}$

Data sources lookup or compute values that can be used elsewhere in terraform configuration.

There are quite a few cases you might need to use them:

- you want to reference resources not managed through terraform
- you want to reference resources managed by a different terraform module
- you want to cleanly compute a value with typechecking, such as with `aws_iam_policy_document`

</details>

<details>
<summary><b><i>70.What are output variables and what `terraform output` does?</i></b></summary>

$\color{green}{\text{Answer}}$

Output variables are named values that are sourced from the attributes of a module. They are stored in terraform state, and can be used by other modules through `remote_state`

</details>

<details>
<summary><b><i>71.Explain "Remote State". When would you use it and how?</i></b></summary>

$\color{green}{\text{Answer}}$

Terraform generates a `terraform.tfstate` json file that describes components/service provisioned on the specified provider. Remote State stores this file in a remote storage media to enable collaboration amongst team.

</details>

<details>
<summary><b><i>72.Explain "State Locking"</i></b></summary>

$\color{green}{\text{Answer}}$

State locking is a mechanism that blocks an operations against a specific state file from multiple callers so as to avoid conflicting operations from different team members. Once the first caller's operation's lock is released the other team member may go ahead to carryout his own operation. Nevertheless Terraform will first check the state file to see if the desired resource already exist and if not it goes ahead to create it.

</details>

<details>
<summary><b><i>73.Aside from `.tfvars` files or CLI arguments, how can you inject dependencies from other modules?</i></b></summary>

$\color{green}{\text{Answer}}$

The built-in terraform way would be to use `remote-state` to lookup the outputs from other modules.
It is also common in the community to use a tool called `terragrunt` to explicitly inject variables between modules.

</details>

<details>
<summary><b><i>74.How do you import existing resource using Terraform import?</i></b></summary>

$\color{green}{\text{Answer}}$

1. Identify which resource you want to import.
2. Write terraform code matching configuration of that resource.
3. Run terraform command `terraform import RESOURCE ID`

eg. Let's say you want to import an aws instance. Then you'll perform following:

1. Identify that aws instance in console
2. Refer to it's configuration and write Terraform code which will look something like:

```Terraform
resource "aws_instance" "tf_aws_instance" {
  ami           = data.aws_ami.ubuntu.id
  instance_type = "t3.micro"

  tags = {
    Name = "import-me"
  }
}
```

3. Run terraform command `terraform import aws_instance.tf_aws_instance i-12345678`

</details>

## State

<details>
<summary><b><i>75.Can you name three different things included in the state file?</i></b></summary>

$\color{green}{\text{Answer}}$

- The representation of resources - JSON format of the resources, their attributes, IDs, ... everything that required to identify the resource and also anything that was included in the .tf files on these resources
- Terraform version
- Outputs

</details>

<details>
<summary><b><i>76.Why does Terraform keep state and how do local and remote state differ?</i></b></summary>

$\color{green}{\text{Answer}}$

Terraform stores state to map real infrastructure objects to the resources declared in code, keep track of dependencies, detect drift, and speed up planning by caching attribute data.

- Local state is stored in a `terraform.tfstate` file on disk and is suitable for quick experiments or single-operator workflows.
- Remote state lives in a backend (such as S3, GCS, Terraform Cloud) that can enforce locking, access controls, and versioning so teams share a single source of truth.

Always choose a remote backend once there is more than one operator or automation pipeline touching the configuration.

</details>

<details>
<summary><b><i>77.Why does it matter where you store the tfstate file? In your answer make sure to address the following:

- Public vs. Private
- Git repository vs. Other locations

</i></b></summary>

$\color{green}{\text{Answer}}$

- tfstate contains credentials in plain text. You don't want to put it in publicly shared location.
- tfstate shouldn't be modified concurrently so putting it in a shared location available for everyone with "write" permissions might lead to issues. (Terraform remote state doesn't has this problem).
- tfstate is an important file. As such, it might be better to put it in a location that has regular backups and good security.

As such, tfstate shouldn't be stored in git repositories. secured storage such as secured buckets, is a better option.

</details>

<details>
<summary><b><i>78.True or False? it's common to edit terraform state file directly by hand and even recommended for many different use cases</i></b></summary>

$\color{green}{\text{Answer}}$

False. You should avoid as much possible to edit Terraform state files directly by hand. Prefer supported commands such as `terraform state mv`, `terraform state rm`, or `terraform state replace-provider` so the CLI keeps metadata consistent.

</details>

<details>
<summary><b><i>79.Why storing state file locally on your computer may be problematic?</i></b></summary>

$\color{green}{\text{Answer}}$

In general, storing state file on your computer isn't a problem. It starts to be a problem when you are part of a team that uses Terraform and then you would like to make sure it's shared. In addition to being shared, you want to be able to handle the fact that different teams members can edit the file and can do it at the same time, so locking is quite an important aspect as well.

</details>

<details>
<summary><b><i>80.Mention some best practices related to tfstate</i></b></summary>

$\color{green}{\text{Answer}}$

- Don't edit it manually. tfstate was designed to be manipulated by terraform and not by users directly.
- Store it in secured location (since it can include credentials and sensitive data in general).
- Backup it regularly so you can roll-back easily when needed.
- Store it in remote shared storage. This is especially needed when working in a team and the state can be updated by any of the team members.
- Enabled versioning if the storage where you store the state file, supports it. Versioning is great for backups and roll-backs in case of an issue.
- Designate "state owners" who review access, rotate credentials, and execute migrations.
- Keep `.tfstate` files and the `.terraform/` directory out of version control (`.gitignore`) and encrypt any ad-hoc backups.

</details>

<details>
<summary><b><i>81.How and why concurrent edits of the state file should be avoided?</i></b></summary>

$\color{green}{\text{Answer}}$

If there are two users or processes concurrently editing the state file it can result in invalid state file that doesn't actually represents the state of resources.

To avoid that, Terraform can apply state locking if the backend supports that. For example, AWS s3 supports state locking and consistency via DynamoDB. Often, if the backend supports it, Terraform will make use of state locking automatically so nothing is required from the user to activate it. Automation pipelines should wait for locks to clear instead of forcing unlocks.

</details>

<details>
<summary><b><i>82.Describe how you manage state file(s) when you have multiple environments (e.g. development, staging and production)</i></b></summary>

$\color{green}{\text{Answer}}$

Probably no right or wrong answer here, but it seems, based on different source, that the overall preferred way is to have a dedicated state file per environment.

Common patterns:

- Separate backend configurations per environment (different S3 prefixes or even different buckets and DynamoDB tables).
- Distinct workspaces or directories when you need isolated state plus different credentials.
- Terraform Cloud organizations/workspaces mapped to environments with role-based access control.

</details>

<details>
<summary><b><i>83.Why storing state in versioned control repo is not a good idea?</i></b></summary>

$\color{green}{\text{Answer}}$

- Sensitive data: some resources may specify sensitive data (like passwords and tokens) and everything in a state file is stored in plain text.
- Prone to errors: when working with Git repos, you mayo often find yourself switch branches, checkout specific commits, perform rebases, ... all these operations may end up in you eventually performing `terraform apply` on non-latest version of your Terraform code. Keeping state outside Git eliminates that risk.
- Lack of locking and audit trails compared to managed backends.

</details>

### Terraform Backend

<details>
<summary><b><i>84.What's a Terraform backend? What is the default backend?</i></b></summary>

$\color{green}{\text{Answer}}$

Terraform backend determines how the Terraform state is stored and loaded. By default the state is local, but it's possible to set a remote backend.

</details>

<details>
<summary><b><i>85.How do you configure an AWS S3 backend with DynamoDB state locking?</i></b></summary>

$\color{green}{\text{Answer}}$

Use a remote backend when you need a shared, durable source of truth. A minimal configuration looks like:

```hcl
terraform {
  required_version = ">= 1.6.0"

  backend "s3" {
    bucket         = "my-tfstate-bucket"
    key            = "prod/network/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "tf-locks"
    encrypt        = true
  }
}
```

- Create the S3 bucket with versioning, default encryption, and block public access before enabling the backend.
- Provision a DynamoDB table with the primary key `LockID` so Terraform can acquire locks.
- Use IAM least privilege policies that allow only state operations on the bucket and table to reduce blast radius.

</details>

<details>
<summary><b><i>86.Which commands help you inspect, migrate, and safely manipulate Terraform state?</i></b></summary>

$\color{green}{\text{Answer}}$

```bash
terraform init -migrate-state
terraform plan -refresh-only
terraform state list
terraform show -json | jq '.values.root_module.resources[].address' | head
terraform state mv module.vpc.aws_subnet.public[0] module.vpc.aws_subnet.public_a
```

- `terraform init -migrate-state`: moves an existing local state file into the configured backend with locking.
- `terraform plan -refresh-only`: detects drift by refreshing remote object attributes without proposing changes.
- `terraform state list`: confirms which objects are tracked in the state after migrations or imports.
- `terraform show -json`: enables scripted inspections (paired here with `jq`) so you can audit addresses or metadata.
- `terraform state mv`: renames or relocates resources/modules without recreation, useful during refactors.

</details>

<details>
<summary><b><i>87.What best practices keep Terraform state secure and reliable?</i></b></summary>

$\color{green}{\text{Answer}}$

- Encrypt and version your remote backend (for example `aws_s3_bucket_versioning` plus SSE-KMS on S3).
- Enforce locking (DynamoDB, GCS locking, or Terraform Cloud workspaces) and monitor stuck locks.
- Grant IAM minimum privileges and rotate access keys; automation should assume roles with short-lived credentials.
- Schedule automated backups of the backend (S3 replication, DynamoDB PITR) and periodically test restores.
- Document "state owner" responsibility, incident response, and break-glass steps for unlocks or manual edits (should be last resort).

</details>

<details>
<summary><b><i>88.How do you migrate from local state to a new remote backend?</i></b></summary>

$\color{green}{\text{Answer}}$

1. Provision backend resources (for example an S3 bucket with versioning and a DynamoDB table) from a separate bootstrap configuration.
2. Add the backend block to your Terraform configuration and run `terraform init -migrate-state`.
3. Verify the migration with `terraform state list` or `terraform state pull` and keep a secure backup of the previous file.
4. Remove or archive the local `terraform.tfstate` only after confirming new plans operate against the remote backend.

</details>

<details>
<summary><b><i>89.How `terraform apply` workflow is different when a remote backend is used?</i></b></summary>

$\color{green}{\text{Answer}}$

It starts with acquiring a state lock so others can't modify the state at the same time. The apply will also download the latest state snapshot before planning and upload the updated state atomically after the run completes.

</details>

<details>
<summary><b><i>90.What would be the process of switching back from remote backend to local?</i></b></summary>

$\color{green}{\text{Answer}}$

1. You remove the backend code and perform `terraform init` to switch back to `local` backend.
2. You remove the resources that are the remote backend itself.
3. Archive the latest remote state file so you can recover if the local copy gets corrupted.

</details>

<details>
<summary><b><i>91.True or False? it's NOT possible to use variable in a backend configuration</i></b></summary>

$\color{green}{\text{Answer}}$

That's true and quite a limitation as it means you'll have to go to the resources of the remote backend and copy some values to the backend configuration.

One way to deal with it is using partial configurations in a completely separate file from the backend itself and then load them with `terraform init -backend-config=some_backend_partial_conf.hcl`.

</details>

<details>
<summary><b><i>92.Is there a way to obtain information from a remote backend/state using Terraform?</i></b></summary>

$\color{green}{\text{Answer}}$

Yes, using the concept of data sources. There is a data source for a remote state called "terraform_remote_state".

You can use it the following syntax `data.terraform_remote_state.<NAME>.outputs.<ATTRIBUTE>`

</details>

<details>
<summary><b><i>93.How does a remote state backend improve collaboration for a Terraform project?</i></b></summary>

$\color{green}{\text{Answer}}$

By storing the state file in a shared location enabling multiple people or processes to work with the same state. A remote state backend improves collaboration on Terraform projects by addressing the core challenge of sharing infrastructure state. When a team works on infrastructure, everyone needs access to the current state to safely make changes, and locking prevents clashing applies.

</details>

### Workspaces

<details>
<summary><b><i>94.Explain what is a Terraform workspace</i></b></summary>

$\color{green}{\text{Answer}}$

[developer.hashicorp.com](https://developer.hashicorp.com/terraform/language/state/workspaces): "The persistent data stored in the backend belongs to a workspace. The backend initially has only one workspace containing one Terraform state associated with that configuration. Some backends support multiple named workspaces, allowing multiple states to be associated with a single configuration."

</details>

<details>
<summary><b><i>95.True or False? Each workspace has its own state file</i></b></summary>

$\color{green}{\text{Answer}}$

True

</details>

<details>
<summary><b><i>96.Why workspaces might not be the best solution for managing states for different environments? like staging and production</i></b></summary>

$\color{green}{\text{Answer}}$

One reason is that all the workspaces are stored in one location (as in one backend) and usually you don't want to use the same access control and authentication for both staging and production for obvious reasons. Also working in workspaces is quite prone to human errors as you might accidentally think you are in one workspace, while you are working a completely different one.

</details>

### State Hands-On

<details>
<summary><b><i>97.Which command will produce a state file?</i></b></summary>

$\color{green}{\text{Answer}}$

`terraform apply`

</details>

<details>
<summary><b><i>98.How to inspect current state?</i></b></summary>

$\color{green}{\text{Answer}}$

`terraform show`

</details>

<details>
<summary><b><i>99.How to list resources created with Terraform?</i></b></summary>

$\color{green}{\text{Answer}}$

`terraform state list`

</details>

<details>
<summary><b><i>100.How do you rename an existing resource?</i></b></summary>

$\color{green}{\text{Answer}}$

`terraform state mv`

</details>

<details>
<summary><b><i>101.How to create a new workspace?</i></b></summary>

$\color{green}{\text{Answer}}$

`terraform workspace new <WORKSPACE_NAME>`

</details>

<details>
<summary><b><i>102.How to identify which workspace are you using?</i></b></summary>

$\color{green}{\text{Answer}}$

`terraform workspace show`

</details>

## Terraform Structures and Syntax

### Lists

<details>
<summary><b><i>103.How to define an input variable which is a list of numbers?</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
variable "list_of_nums" {
  type = list(number)
  description = "An example of list of numbers"
  default = [2, 0, 1, 7]
}
```

</details>

<details>
<summary><b><i>104.How to create a number of resources based on the length of a list?</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
resource "some_resource" "some_name" {
  count = length(var.some_list)
}
```

</details>

<details>
<summary><b><i>105.You have a list variable called "users" with an object containing a name attribute like this:

```Terraform
variable "users" {
  type = list(object({
    name = string
    age  = number
  }))
}
```

How to access the name attribute of the second item in that list?

</i></b></summary>

$\color{green}{\text{Answer}}$

`users[1].name`

</details>

<details>
<summary><b><i>106.Given the same list, how to access attribute "name" of all items?</i></b></summary>

$\color{green}{\text{Answer}}$

`users[*].name`

</details>

### Loops

<details>
<summary><b><i>107.What loops are useful for in Terraform?</i></b></summary>

$\color{green}{\text{Answer}}$

The most common use case is when you need to create multiple resources with only a slight difference (like different name). Instead of defining multiple separate resources, you can define it once and create multiple instances of it using loops.

</details>

<details>
<summary><b><i>108.Demonstrate how to define a simple Terraform loop</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
resource "aws_instance" "server" {
  count = 15
}
```

The above configuration will create 15 aws instances.

</details>

<details>
<summary><b><i>109.How to create multiple AWS instances but each with a different name?</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
resource "aws_instance" "server" {
  count = 6

  tags = {
    Name = "instance-${count.index}"
  }
}
```

The above configuration will create 6 instances, each with a different name.

</details>

<details>
<summary><b><i>110.You have the following variable defined in Terraform

```Terraform
variable "users" {
  type    = list(string)
  default = ["mario", "luigi", "peach"]
}
```

How to use it to create users on one of the public clouds (or any other platform, infra)?

</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
resource "aws_iam_user" "user" {
  count = length(var.users)

  name = var.users[count.index]
}
```

</details>

<details>
<summary><b><i>111.Is there any limitation to "count" meta-argument?</i></b></summary>

$\color{green}{\text{Answer}}$

- `count` isn't supported within an inline block
- It's quite limited when it comes to lists.You'll notice that modifying items in lists or even operations like removal sometimes interpreted in a way you didn't expect. For example, removing an item from a list, may shift other items to a new position and since each position represents a resource with count, that may lead to a result where wrong resources are being modified and removed. There are ways to do deal it, but still using count with lists is not always straightforward

</details>

<details>
<summary><b><i>112.What's a for_each loop? How is it different from "count"?</i></b></summary>

$\color{green}{\text{Answer}}$

- for_each can applied only on collections like maps or sets (as opposed to count that can be applied on lists)
- for_each helps to deal with the limitation of `count` which isn't optimal for use cases of modifying lists
- for_each supports inline blocks as opposed to `count`

</details>

<details>
<summary><b><i>113.Demonstrate how to use the for_each loop</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
resource “google_compute_instance” “instances” {

  for_each = var.names_map
  name = each.value
}
```

</details>

<details>
<summary><b><i>114.The following resource tries to use for_each loop on a list of strings but it fails, why?

```Terraform
resource “google_compute_instance” “instances” {

  for_each = var.names
  name = each.value
}
```

</i></b></summary>

$\color{green}{\text{Answer}}$

for_each can applied only on collections like maps or sets so the list should be converted to a set like this: `for_each = toset(var.names)`

</details>

<details>
<summary><b><i>115.How to use for_each loop for inline blocks?</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
resource "some_instance" "instance" {

dynamic "tag" {
  for_each = var.tags

  content {
    key   = tag.key
    value = tag.value
    }
  }
}
```

</details>

<details>
<summary><b><i>116.There is a list variable called "users". You would like to define an output variable with a value of all users in uppercase. How to achieve that?</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
output "users" {
  value = [for name in var.user_names : upper(name)]
}
```

</details>

<details>
<summary><b><i>117.What's the result of the following code?

```Terraform
resource "random_integer" "num" {
  min = 20
  max = 17
}

resource "aws_instance" "instances" {
  count = random_integer.num.results
}
```

</i></b></summary>

$\color{green}{\text{Answer}}$

The above code will fail as it's not possible to reference resource outputs with count, because Terraform has to compute count before any resources are created (or modified).

</details>

<details>
<summary><b><i>118.There is a variable called "values" with the following value: ["mario", "luigi", "peach"]. How to create an output variable with the string value of the items in the list: "mario, luigi, peach," ?</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
output "users" {
  value = "%{ for name in var.values }${name}, %{ endfor }"
}
```

</details>

<details>
<summary><b><i>119.There is a list variable called "users". You would like to define an output variable with a value of all users in uppercase but only if the name is longer than 3 characters. How to achieve that?</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
output "users" {
  value = [for name in var.user_names : upper(name) if length(name) > 3]
}
```

</details>

### Maps

<details>
<summary><b><i>120.There is a map called "instances"

- How to extract only the values of that map?
- How to extract only the attribute "name" from each value?

</i></b></summary>

$\color{green}{\text{Answer}}$

- Using the values built-in function: `values(instances)`
- `values(instances)[*].name`

</details>

<details>
<summary><b><i>121.You have a map variable, called "users", with the keys "name" and "age". Define an output list variable with the following "my name is {name} and my age is {age}"</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
output "name_and_age" {
  value = [for name, age in var.users : "my name is ${name} and my age is ${age}"]
}
```

</details>

<details>
<summary><b><i>122.You have a map variable, called "users", with the keys "name" (string) and "age" (number). Define an output map variable with the key being name in uppercase and value being age in the closest whole number</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
output "name_and_age" {
  value = {for name, age in var.users : upper(name) => floor(age)
}
```

</details>

### Conditionals

<details>
<summary><b><i>123.How to use conditional expressions in Terraform?</i></b></summary>

$\color{green}{\text{Answer}}$

`some_condition ? "value_if_true" : "value_if_false"`

</details>

<details>
<summary><b><i>124.Explain the following condition: `var.x ? 1 : 0`</i></b></summary>

$\color{green}{\text{Answer}}$

If `x` evaluated to true, the result is 1, otherwise (if false) the result is 0.

</details>

<details>
<summary><b><i>125.Explain the following condition: `var.x != "" ? var.x : "yay"`</i></b></summary>

$\color{green}{\text{Answer}}$

If `x` is an empty string the result is "yay", otherwise it's the value of `x` variable

</details>

<details>
<summary><b><i>126.Can conditionals be used with meta-arguments?</i></b></summary>

$\color{green}{\text{Answer}}$

Yes, for example the "count" meta-argument:

```Terraform
resource "aws_instance" "server" {
  count = var.amount ? 1 : 0
  ...
}
```

</details>

<details>
<summary><b><i>127.Is it possible to combine conditionals and loop?</i></b></summary>

$\color{green}{\text{Answer}}$

Yes, for example:

```Terraform
dynamic "tag" {
  for_each = {
    for key, value in var.tags:
    key => value
    if key != ""
  }
}
```

</details>

### Misc

<details>
<summary><b><i>128.What are meta-arguments in Terraform?</i></b></summary>

$\color{green}{\text{Answer}}$

Arguments that affect the lifecycle of a resources (its creation, modification, ...) and supported by Terraform regardless to the type of resource in which they are used.

Some examples:

- count: how many resources to create out of one definition of a resource
- lifecycle: how to treat resource creation or removal

</details>

<details>
<summary><b><i>129.What meta-arguments are you familiar with?</i></b></summary>

$\color{green}{\text{Answer}}$

- count: how many resources to create out of one definition of a resource
- lifecycle: how to treat resource creation or removal
- depends_on: create a dependency between resources

</details>

<details>
<summary><b><i>130.What `templatefile` function does?</i></b></summary>

$\color{green}{\text{Answer}}$

Renders a template file and returns the result as string.

</details>

<details>
<summary><b><i>131.You are trying to use templatefile as part of a module and you use a relative path to load a file but sometimes it fails, especially when others try to reuse the module. How can you deal with that?</i></b></summary>

$\color{green}{\text{Answer}}$

Switch relative paths with what is known as path references. These are fixes: paths like module root path, module expression file path, etc.

</details>

<details>
<summary><b><i>132.How do you test terraform syntax?</i></b></summary>

$\color{green}{\text{Answer}}$

A valid answer could be "I write Terraform configuration and try to execute it" but this makes testing cumbersome and quite complex in general.

There is `terraform console` command which allows you to easily execute terraform functions and experiment with general syntax.

</details>

<details>
<summary><b><i>133.True or False? Terraform console should be used carefully as it may modify your resources</i></b></summary>

$\color{green}{\text{Answer}}$

False. terraform console is ready-only.

</details>

<details>
<summary><b><i>134.You need to render a template and get it as string. Which function would you use?</i></b></summary>

$\color{green}{\text{Answer}}$

`templatefile` function.

</details>

<details>
<summary><b><i>135.Explain what `depends_on` used for and given an example</i></b></summary>

$\color{green}{\text{Answer}}$

`depends_on` used to create an explicit dependency between resources in Terraform. For example, there is an application you would like to deploy in a cluster. If the cluster isn't ready (and also managed by Terraform of course) then you can't deploy the app. In this case, you will define "depends_on" in the app configuration and its value will be the cluster resource.

</details>

## Modules

<details>
<summary><b><i>136.Explain Modules</i></b></summary>

$\color{green}{\text{Answer}}$

[Terraform.io](https://www.terraform.io/language/modules/develop): "A module is a container for multiple resources that are used together. Modules can be used to create lightweight abstractions, so that you can describe your infrastructure in terms of its architecture, rather than directly in terms of physical objects."

In addition, modules are great for creating reusable Terraform code that can be shared and used not only between different repositories but even within the same repo, between different environments (like staging and production). Well-designed modules also expose a small, opinionated surface and hide implementation details.

</details>

<details>
<summary><b><i>137.What makes a Terraform code module? In other words, what a module is from practical perspective?</i></b></summary>

$\color{green}{\text{Answer}}$

Basically any file or files in a directory is a module in Terraform. There is no special syntax to use in order to define a module. The root configuration is itself a module, and any module that is called from it is considered a child module.

</details>

<details>
<summary><b><i>138.When should you use a module instead of inline resources?</i></b></summary>

$\color{green}{\text{Answer}}$

- You need to reuse infrastructure patterns across environments, teams, or regions without copy-paste.
- You want to codify best practices (naming, tagging, security controls) behind a stable interface.
- You need to version and promote infrastructure changes using semantic releases and CI pipelines.
- You want to limit blast radius by updating one module and rolling it out gradually.

</details>

<details>
<summary><b><i>139.What is a recommended layout for a reusable module?</i></b></summary>

$\color{green}{\text{Answer}}$

```text
modules/vpc/
  main.tf
  variables.tf
  outputs.tf
  versions.tf
  README.md
  examples/
    basic/
      main.tf
```

- `main.tf` defines resources, data sources, and locals.
- `variables.tf` contains typed inputs with descriptions and validations.
- `outputs.tf` exposes the minimal set of outputs downstream stacks need.
- `versions.tf` pins compatible Terraform and provider versions.
- `examples/` hosts runnable samples for documentation and testing, usually referenced by CI.

</details>

<details>
<summary><b><i>140.How do you consume a versioned module from a VCS or the Terraform Registry?</i></b></summary>

$\color{green}{\text{Answer}}$

```hcl
module "vpc" {
  source  = "git::https://github.com/org/infra-modules.git//vpc?ref=v1.2.3"
  cidr    = "10.0.0.0/16"
  azs     = ["us-east-1a", "us-east-1b"]
}
```

- For registry modules, use `version` constraints (for example `version = ">= 1.2.0, < 2.0.0"`).
- Always pin module versions to keep plans reproducible and review upstream releases before upgrading.
- Prefer tags or immutable SHAs for VCS sources to guarantee repeatable builds.

</details>

<details>
<summary><b><i>141.How do modules handle inputs, outputs, locals and validation effectively?</i></b></summary>

$\color{green}{\text{Answer}}$

- Define typed variables with defaults and `validation` blocks to guard against invalid CIDRs, AZ counts, or empty strings.
- Use `locals` to transform data or derive names, and combine with `for_each`/`count` for deterministic resource creation.
- Document outputs in `outputs.tf`, mark sensitive ones, and keep outputs minimal to reduce coupling.
- Surface module metadata (like version or tags) through outputs for downstream modules or automation.

</details>

<details>
<summary><b><i>142.Which module anti-patterns should you avoid?</i></b></summary>

$\color{green}{\text{Answer}}$

- Embedding provider blocks inside the module which makes reuse across accounts harder.
- Accepting overly generic `map(any)` inputs that hide required structure instead of typed objects.
- Outputting secrets or credentials without `sensitive = true` or secret stores.
- Creating "god" root modules that mix networking, compute, and application concerns instead of composing smaller modules.
- Copying and pasting modules without versioning, documentation, or automated tests.

</details>

<details>
<summary><b><i>143.How do you test and lint modules during development?</i></b></summary>

$\color{green}{\text{Answer}}$

```bash
terraform -chdir=examples/vpc init
terraform -chdir=examples/vpc validate
terraform -chdir=examples/vpc plan
tflint --module
```

- `terraform validate` catches syntax errors and missing providers.
- Running `plan` against an example stack surfaces integration issues before promotion.
- `tflint --module` adds provider-specific linting; tools like Terratest can provision ephemeral infra for assertions.
- Include these commands in CI so every module change is exercised automatically.

</details>

<details>
<summary><b><i>144.How do you test a Terraform module?</i></b></summary>

$\color{green}{\text{Answer}}$

There are multiple answers, but the most common answer would likely to be using the tool `terratest`, and to test that a module can be initialized, can create resources, and can destroy those resources cleanly. You can also rely on `terraform validate`, `terraform plan` with sample configurations, and linting tools such as `tflint`.

</details>

<details>
<summary><b><i>145.When creating a module, do you prefer to use inline blocks, separate resources or both? why?</i></b></summary>

$\color{green}{\text{Answer}}$

No right or wrong here.

Personally, I prefer to use only separate resources in modules as it makes modules more flexible. So if a resource includes inline blocks, that may limit you at some point.

</details>

<details>
<summary><b><i>146.True or False? Module source can be only local path</i></b></summary>

$\color{green}{\text{Answer}}$

False. It can be a Git URL, HTTP URL, ... for example:

```Terraform
module "some_module" {

  source = "github.com/foo/modules/bar?ref=v0.1"
}
```

</details>

<details>
<summary><b><i>147.Where can you obtain Terraform modules?</i></b></summary>

$\color{green}{\text{Answer}}$

Terraform modules can be found at the [Terrafrom registry](https://registry.terraform.io/browse/modules)

</details>

<details>
<summary><b><i>148.You noticed there are relative paths in some of your modules and you would like to change that. What can you do and why is that a problem in the first place?</i></b></summary>

$\color{green}{\text{Answer}}$

Relative paths usually work fine in your own environment as you are familiar with the layout and paths used, but when sharing a module and making it reusable, you may bump into issues as it runs on different environments where the relative paths may no longer be relevant.

A better approach would be to use `path reference` like one of the following:

- `path.module`: the path of the module where the expression is used
- `path.cwd`: the path of the current working directory
- `path.root`: the path of the root module

</details>

### Modules Hands-On

<details>
<summary><b><i>149.How to use a module?</i></b></summary>

$\color{green}{\text{Answer}}$

The general syntax is:

```hcl
module "<MODULE_NAME>" {
  source  = "<MODULE_SOURCE>"
  version = ">= 1.2.0, < 2.0.0"

  # module inputs
}
```

The critical part is the source which you use to tell Terraform where the module can be found. When the module comes from the registry, you can pin the `version`; for local paths omit that attribute.

</details>

<details>
<summary><b><i>150.Demonstrate using a module called "amazing_modle" in the path "../modules/amazing-module"</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
module "amazing_module" {
  source = "../modules/amazing-module"
}
```

</details>

<details>
<summary><b><i>151.What should be done every time you modify the source parameter of a module?</i></b></summary>

$\color{green}{\text{Answer}}$

Run `terraform init -upgrade` (or `terraform get -update` on older versions) so Terraform downloads the new version of the module and updates the `.terraform/modules` directory.

</details>

<details>
<summary><b><i>152.How to access module output variables?</i></b></summary>

$\color{green}{\text{Answer}}$

The general syntax is `module.<MODULE_NAME>.<OUTPUT_VAR_NAME>`

</details>

<details>
<summary><b><i>153.You would like to load and render a file from module directory. How to do that?</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
script = templatefile("${path.module}/user-data.sh", {
...
})
```

</details>

<details>
<summary><b><i>154.There is a module to create a compute instance. How would you use the module to create three separate instances?</i></b></summary>

$\color{green}{\text{Answer}}$

starting with Terraform 0.13, the `count` meta-argument can be used with modules. So you could use something like this:

```Terraform
module "instances" {
  source = "/some/module/path"

  count = 3
}
```

You can also use it in outputs vars: `value = module.instances[*]`

</details>

<details>
<summary><b><i>155.How to use a module with `for_each` to create networks per availability zone?</i></b></summary>

$\color{green}{\text{Answer}}$

```hcl
module "subnet" {
  source   = "../modules/subnet"
  for_each = toset(var.azs)

  name = "subnet-${each.key}"
  az   = each.value
}
```

`for_each` keeps addresses stable and lets you add or remove AZs without re-creating the entire module.

</details>

### Interview Cheatsheet

- Remote state belongs in an encrypted, versioned S3 bucket with a DynamoDB table for locking.
- Run `terraform init -migrate-state` when enabling a backend so existing state moves safely.
- Detect drift quickly with `terraform plan -refresh-only` before every change.
- Script state reviews with `terraform show -json | jq '.values.root_module.resources[].address'`.
- Keep `.tfstate*` out of Git; grant IAM least privilege and rotate state access credentials.
- Structure reusable modules with `main.tf`, `variables.tf`, `outputs.tf`, `versions.tf`, `README.md`, and an `examples/` folder.
- Pin module versions (`?ref=` or `version` constraints) to make plans reproducible and review upgrades deliberately.
- Validate modules in CI using `terraform validate`, `terraform plan` on examples, and `tflint --module`.
- Avoid module anti-patterns like embedding provider blocks, exposing secrets, or hyper-generic inputs.
- Use `locals` plus `for_each` inside modules for predictable names and per-environment customization.

## Import

<details>
<summary><b><i>156.Explain Terraform's import functionality</i></b></summary>

$\color{green}{\text{Answer}}$

`terraform import` is a CLI command used for importing an existing infrastructure into Terraform's state.

It's does NOT create the definitions/configuration for creating such infrastructure.

</details>

<details>
<summary><b><i>157.State two use cases where you would use `terraform import`</i></b></summary>

$\color{green}{\text{Answer}}$

1. You have existing resources in one of the providers and they are not managed by Terraform (as in not included in the state)
2. You lost your tfstate file and need to rebuild it

</details>

## Version Control

<details>
<summary><b><i>158.You have a Git repository with Terraform files but no .gitignore. What would you add to a .gitignore file in Terraform repository?</i></b></summary>

$\color{green}{\text{Answer}}$

```
**/.terraform/*
*.tfstate
*.tfstate.*
*.tfvars
*.tfvars.json
```

You don't want to store state file nor any downloaded providers in .terraform directory. It also doesn't makes sense to share/store the state backup files.

</details>

## AWS

<details>
<summary><b><i>159.What happens if you update user_data in the following case and apply the changes?

```Terraform
resource "aws_instance" "example" {
 ami = "..."
 instance_type = "t2.micro"

 user_data = <<-EOF
             #!/bin/bash
             echo "Hello, World" > index.xhtml
 EOF
}
```

</i></b></summary>

$\color{green}{\text{Answer}}$

Nothing, because user_data is executed on boot so if an instance is already running, it won't change anything.

To make it effective you'll have to use `user_data_replace_on_change = true`.

</details>

<details>
<summary><b><i>160.You manage ASG with Terraform which means you also have "aws_launch_configuration" resources. The problem is that launch configurations are immutable and sometimes you need to change them. This creates a problem where Terraform isn't able to delete ASG because they reference old launch configuration. How to do deal with it?</i></b></summary>

$\color{green}{\text{Answer}}$

Add the following to "aws_launch_configuration" resource

```Terraform
lifecycle {
  create_before_destroy = true
}
```

This will change the order of how Terraform works. First it will create the new resource (launch configuration). then it will update other resources to reference the new launch configuration and finally, it will remove old resources

</details>

<details>
<summary><b><i>161.How to manage multiple regions in AWS provider configuration?</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
provider "aws" {
  region = "us-west-1"
  alias = "west_region"
}

provider "aws" {
  region = "us-east-1"
  alias = "east_region"
}

data "aws_region" "west_region" {
  provider = aws.west_region
}

data "aws_region" "east_region" {
  provider = aws.east_region
}
```

To use it:

```Terraform
resource "aws_instance" "west_region_instance" {
  provider = aws.west_region
  instance_type = "t2.micro"
  ...
}
```

</details>

<details>
<summary><b><i>162.Assuming you have multiple regions configured and you would like to use a module in one of them. How to achieve that?</i></b></summary>

$\color{green}{\text{Answer}}$

```Terraform
module "some_module" {
  source = "..."

  providers = {
    aws = aws.some_region
  }

  ...
}
```

</details>

<details>
<summary><b><i>163.How to manage multiple AWS accounts?</i></b></summary>

$\color{green}{\text{Answer}}$

One way is to define multiple different provider blocks, each with its own "assume_role"

```Terraform
provider "aws" {
  region = "us-west-1"
  alias = "some-region"

  assume_role {
    role_arn = "arn:aws:iam::<SOME_ACCOUNT_ID>:role/<SOME_ROLE_NAME>"
  }
}
```

</details>

## Validations

<details>
<summary><b><i>164.How would you enforce users that use your variables to provide values with certain constraints? For example, a number greater than 1</i></b></summary>

$\color{green}{\text{Answer}}$

Using `validation` block

```Terraform
variable "some_var" {
  type = number

  validation {
    condition = var.some_var > 1
    error_message = "you have to specify a number greater than 1"
  }

}
```

</details>

## Secrets

<details>
<summary><b><i>165.What's the issue with the following provider configuration?

```Terraform
provider "aws" {
  region = "us-west-1"

  access_key = "blipblopblap"
  secret_key = "bipbopbipbop"
}
```

</i></b></summary>

$\color{green}{\text{Answer}}$

It's not secure! you should never store credentials in plain text this way.

</details>

<details>
<summary><b><i>166.What can you do to NOT store provider credentials in Terraform configuration files in plain text?</i></b></summary>

$\color{green}{\text{Answer}}$

1. Use environment variables
2. Use password CLIs (like 1Password which is generic but there also specific provider options like aws-vault)

</details>

<details>
<summary><b><i>167.How can you manage secrets/credentials in CI/CD?</i></b></summary>

$\color{green}{\text{Answer}}$

That very much depends on the CI/CD system/platform you are using.

- GitHub Actions: Use Open ID Connect (OIDC) to establish connection with your provider. You then can specify in your GitHub Actions workflow the following:

```yaml
- uses: aws-actions/configure-aws-credentials@v1
with:
 role-to-assume: arn:aws:iam::someIamRole
 aws-region: ...
```

- Jenkins: If Jenkins runs on the provider, you can use the provider access entities (like roles, policies, ...) to grant the instance, on which Jenkins is running, access control
- CircleCI: you can use `CircleCI Context` and then specify it in your CircleCI config file

```yaml
context:
- some-context
```

</details>

<details>
<summary><b><i>168.What are the pros and cons of using environment variables for managing secrets in Terraform configurations?</i></b></summary>

$\color{green}{\text{Answer}}$

Pros:

- You avoid using secrets directly in configurations in plain text
- free (no need to pay for secret management platforms/solutions)
- Straightforward to use

Cons:

- Configurations might not be usable without the environment variables which may make impact the user experience as the user has to know what environment variables he should pass for everything to work properly
- Mostly managed outside of Terraform mechanisms which makes it hard to enforce, track, ... anything that is related to secrets when it depends on the user to pass environment variables

</details>

<details>
<summary><b><i>169.True or False? If you pass secrets with environment variables, they are not visible in your state file</i></b></summary>

$\color{green}{\text{Answer}}$

False. State files include sensitive data as it is. Which means it's very important that wherever you store your state file, it's encrypted and accessible only to those who should be able to access it.

</details>

<details>
<summary><b><i>170.True or False? If you pass secrets from a centralized secrets store (like Hashicorp Vault) they are not visible in plan files (terraform plan)</i></b></summary>

$\color{green}{\text{Answer}}$

False. It doesn't matter where your secrets store (file, environment variables, centralized secrets store), they will be visible in both state file and plan output.

</details>

## Production

This section is about how Terraform is actually used in real-life scenarios and organizations.

<details>
<summary><b><i>171.What structure layout do you use for your projects?</i></b></summary>

$\color{green}{\text{Answer}}$

There is no right or wrong answer, just what you personally adopted or your team, and being able to explain why.

One common approach is to have a separate directory for each environment.

```
terraform_project/
  staging/
  production/
```

Each environment has its own backend (as you don't want to use the same authentication and access controls for all environments)

Going further, under each environment you'll separate between components, applications and services

```
terraform_project/
  staging/
    applications/
      some-app-service-1/
      some-app-service-2/
    databases/
      mongo/
      postgres/
    networking/
```

</details>

<details>
<summary><b><i>172.What files do you have you have in your Terraform projects?</i></b></summary>

$\color{green}{\text{Answer}}$

Again, no right or wrong answer. Just your personal experience.

- main.tf
- providers.tf
- outputs.tf
- variables.tf
- dependencies.tf

Each one of these files can be divided to smaller parts if needed (no reason to maintain VERY long files)

</details>

<details>
<summary><b><i>173.An engineer in your team complains about having to copy-paste quite a lot of code between different folders and files of Terraform. What would you do?</i></b></summary>

$\color{green}{\text{Answer}}$

Suggest to use Terraform modules.

</details>

<details>
<summary><b><i>174.When working with nested layout of many directories, it can make it cumbresome to run terraform commands in many different folders. How to deal with it?</i></b></summary>

$\color{green}{\text{Answer}}$

There are multiple ways to deal with it:

1. Write scripts that perform some commands recursively with different conditions
2. Use tools like Terragrunt where you commands like "run-all" that can run in parallel on multiple different paths

</details>

<details>
<summary><b><i>175.One of the engineers in your team complains the inline shell scripts are quite big and maintaining them in Terraform files seems like a bad idea. What would you do?</i></b></summary>

$\color{green}{\text{Answer}}$

A good solution for not including shell scripts inline (as in inside terraform configuration files) is to keep them in a separate file and then use the terraform `templatefile` function to render and get them as a string

</details>

<details>
<summary><b><i>176.You noticed a lot of your Terraform code/configuration is duplicated, between repositories and also within the same repository between different directories. What one way you may adopt that will help handling with that?</i></b></summary>

$\color{green}{\text{Answer}}$

Using Terraform modules can help greatly with duplicated code and so different environments for example (staging and production) can reuse the same code by using the same modules.

</details>

<details>
<summary><b><i>177.You noticed your Terraform code includes quite a lot of hardcoded values (like ports, subnets, ...) and they are duplicated in many locations. How'd you deal with it?</i></b></summary>

$\color{green}{\text{Answer}}$

Using variables might not be a good solution because some things shouldn't be exposed and accidentally overridden. In such case you might want to use the concept of `locals`

</details>

<details>
<summary><b><i>178.Every time there is a change in tags standards (for example your team decided to change one of the tags' name) you find yourself changing tags in multiple files and you find the process quite tedious. What can be done about it?</i></b></summary>

$\color{green}{\text{Answer}}$

Instead of defining tags at resource level, consider using `default_tags` as part of the provider configuration.

</details>

<details>
<summary><b><i>179.You would like to change the name of a resource but afraid to cause downtime. What can be done?</i></b></summary>

$\color{green}{\text{Answer}}$

If it's a matter of changing a resource name, you could make use of `terraform state mv <ORIGINAL_RESOURCE_NAME> <NEW_RESOURCE_NAME>`

</details>

<details>
<summary><b><i>180.You try to deploy a cluster and an app on that cluster, but the app resource was created before the cluster. How to manage such situation?</i></b></summary>

$\color{green}{\text{Answer}}$

Use the meta-argument `depends_on` in the app resource definition. This way the app will depend on the cluster resource and order will be maintained in creation of the resources.

</details>
