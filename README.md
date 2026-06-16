# Terraform Azure Virtual Network and subnet

This project demonstrates how to create an Azure Virtual Network (VNet) using Terraform Infrastructure as Code (IaC).

## Project Overview

The purpose of this project is to provision Azure networking resources using Terraform and understand infrastructure automation concepts.

Resources created in this project:

* Azure Resource Group
* Azure Virtual Network (VNet)
* Subnets (if configured)
* Provider configuration

## Project Structure

```bash
03-terraform-azure-virtual-network/
│── main.tf
│── provider.tf
│── .gitignore
│── README.md
```

## Prerequisites

Before running this project, ensure the following are installed:

* Terraform
* Azure CLI
* Active Azure Subscription

## Authentication

Login to Azure:

```bash
az login
```

## Terraform Commands

Initialize Terraform:

```bash
terraform init
```

Validate configuration:

```bash
terraform validate
```

Preview changes:

```bash
terraform plan
```

Apply infrastructure:

```bash
terraform apply
```


## Learning Objectives

* Understand Terraform basics
* Learn Azure provider configuration
* Create Azure networking resources
* Practice Infrastructure as Code (IaC)

## Author

Ranjeet Kumar

---

⭐ If you found this project useful, consider giving it a star.
