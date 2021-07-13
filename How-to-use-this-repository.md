
Any resource created by this repository will mean using Terraform. In this repository we have automation to create virtual private cloud networks (VPCs), subnets, security groups, load balancers, auto-scaling groups and much more, basically the whole environment.

Ideally, no one should be running the Terraform scripts directly. Terraform generates status files and Amazon Machine Image (AMI) versions that need to be managed centrally. If different people clone the repository and run Terraform from their laptops, they could be wiping instances and services in AWS created by other people, because Terraform cannot handle concurrency at all.

Therefore, we need to run all the automation from a centralised point, using a Jenkins server:

https://jenkins.dev.jagho.tk