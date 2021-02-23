# Lecture
* Make sure to set Billing Alarms on AWS (CloudWatch) and Azure (Cost Management)
  * for AWS use an extra Role with credentials
## Developer Theory:
### Immutable and Mutable 
* Immutable == You can start of change the code (Terraform)
* Mutable == Change the code all you want and the environment stays the same (Ansible)
### Declarative vs. Imperative
* Declarative == Tell me what to do, not how to do it (Terraform, CloudFormation, Go)
  * Describe the Outcome
  * The system is smart, you don't care
* Imperative == Tell me how to do it (Java, C#, C++)
  * Explicit Instructions
  * The system is stupid, you are smart
* Python is an example for both
### Object Oriented Programming, Functional Programming, Procedural
* Object Oriented Programming == Defining classes, objects of those classes, and methods
* Functional Programming == like a mathematical function
* Procedural == A set of steps
* Imperative -> Procedural -> OOP (Depending on your programming style wanted, OOP is possible for both)
* Declarative -> Functional -> OOP

# Projects
## Project 3: Reusable and clean PowerShell code

### Hacks:
* Install AZ module for PS: https://docs.microsoft.com/en-us/powershell/azure/install-az-ps?view=azps-5.5.0
* Login via: `Connect-AzAccount`
* Azure PowerShell != Azure CLI
* Azure PowerShell is strictly for Windows PowerShell and PowerShell Core
* Azure CLI has cross-platform support for Windows, Mac and Linux

### Key Takeaways:
* Give the people the option to use your code as a function or like a standard command line
* Make Code reusable
* Avoid hard coded parameters


## Project 4: Linting in PowerShell and Python

### Hacks:
* What is linting? 
`Linting is the automated checking of your source code for programmatic and stylistic errors. This is done by using a lint tool (otherwise known as linter). ... The term linting originally comes from a Unix utility for C. There are many code linters available for various programming languages today.`
* Linting == automated way to ensure your code looks the way you want it to look
* Install Python Linter: `pip install pylint`
* Linting Command for PS: Invoke-ScriptAnalyzer -Path .
* Linting Command for py: pylint file

### Key Takeaways:
* Linting enables you to provide good code and also gives you best practices.

## Project 5: Testing in PowerShell and Python
### Hacks:
* Test command PS: invoke-pester .\New-ResourceGroup_test.ps1
* To Test with Pester you need to install Pester Module: Install-Module -Name Pester -RequiredVersion 5.0.2
* Link to Pester Framework: https://pester.dev

### Key Takeaways:
* When you test have every angle in mind!

