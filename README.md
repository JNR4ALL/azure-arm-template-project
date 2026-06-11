# Azure ARM Template Virtual Machine Deployment

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using Azure Resource Manager (ARM) Templates.

The deployment provisions the following Azure resources:

* Virtual Machine (VM)
* Virtual Network (VNet)
* Subnet
* Network Interface (NIC)
* Public IP Address
* Network Security Group (NSG)

## ARM Template Components

### Parameters

Used to provide dynamic values such as:

* VM Name
* Administrator Username
* Deployment Location

### Variables

Used to define reusable values throughout the template.

### Resources

Defines all Azure resources deployed by the template.

### Outputs

Provides deployment information such as resource identifiers and public IP addresses.

## Deployment Process

1. Created a Resource Group in Azure.
2. Opened Deploy a Custom Template.
3. Uploaded and validated the ARM Template.
4. Entered deployment parameters.
5. Executed deployment through Azure Portal.
6. Verified successful resource creation.

## Verification

Deployment was successfully verified through Azure Portal. The deployed Virtual Machine, networking resources, and public IP address were confirmed to be operational.

## Conclusion

This project successfully demonstrated Infrastructure as Code (IaC) principles using Azure ARM Templates for automated cloud resource deployment.
