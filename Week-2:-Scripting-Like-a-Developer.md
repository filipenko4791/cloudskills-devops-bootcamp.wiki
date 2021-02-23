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
Key Takeaways:
* Give the people the option to use your code as a function or like a standard command line
* Make Code reusable
* Avoid hard coded parameters
