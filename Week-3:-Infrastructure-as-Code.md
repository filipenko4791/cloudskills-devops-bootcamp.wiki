# Lecture
## What is Infrastructure as Code?
* Defining Infrastructure with code an manage it like a developer (functions, parameters, ....)
* bridging the caps and improve collaborations
* Automation needs upfront investment (doing the task is faster than automating it, BUT it is faster automated the next times) vs. consider: How often do you do the task in the future, how much faster will you be by automating it
* Code: 
  * Reusability
  * Consistency
  * Transparency 

# Projects
## Project 1: Building an ARM template for Virtual Machine deployment in Azure
* Install Azure ARM extension in VS Code
* Install Azure CLI
* `az login`
* `az deployment group create --resource-group cloudskillsbootcamp --template-file .\template.json -p admin Passwort=""`
* `[Errno 2] No such file or directory: '.\\template2.json'`
* To fix error don't use the slashes for the filename: `az deployment group create --resource-group cloudskillsbootcamp --template-file template.json -p admin Passwort=""`
##Project 2: Building a Terraform module to create a virtual network in AWS
* Terraform is Plattform agnostic
* Creating a main module: Code for deploying modules (https://www.terraform.io/docs/language/modules/develop/index.html)
* Normally you create 3 modules:
  * main
  * output
  * variables
* Using terraform provider to communicate with cloud provider api (e.g. AWS Provider)
* To build main.tf for AWS resources go to https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/instance
* Search for AWS resources in registry
* Copy and paste the script



