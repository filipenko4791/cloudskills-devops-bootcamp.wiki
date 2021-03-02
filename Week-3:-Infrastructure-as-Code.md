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
* To fix error don't use the slashes for the filename: `az deployment group create --resource-group cloudskillsbootcamp --template-file .\template.json -p admin Passwort=""`
