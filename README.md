## Hi there 👋

<# Multi-Cloud VM Deployment Pipeline

[![Packer](https://img.shields.io/badge/Build-Packer-orange.svg)](https://www.packer.io/)
[![Terraform](https://img.shields.io/badge/Deploy-Terraform-7B42BC.svg)](https://www.terraform.io/)
[![VMware](https://img.shields.io/badge/Platform-VMware-blue.svg)](https://www.vmware.com/)
[![Azure](https://img.shields.io/badge/Platform-Azure-0078D4.svg)](https://azure.microsoft.com/)

An automated pipeline for building and deploying a standardized web server across multiple cloud platforms. This project leverages Packer to create a "golden image" and Terraform to provision and deploy virtual machines, ensuring consistency and repeatability in hybrid cloud environments.

### **Core Technologies**

- **Packer:** Builds a standardized virtual machine image with a pre-configured OS, security updates, and a web server role.
- **Terraform:** Manages the provisioning and deployment of infrastructure, using the Packer-generated images.
- **VMware vSphere:** The on-premises virtualization platform for deploying and managing virtual machines.
- **Microsoft Azure:** The public cloud environment for deploying and managing cloud resources.
- **PowerShell / Bash:** Used within Packer to automate the operating system configuration.

### **Workflow**

The project follows a two-stage workflow: **Build** and **Deploy**.

 +--------------------+      +--------------------+
 |   Packer Build     |      |  Terraform Deploy  |
+--------------------+      +--------------------+
         |                       |
(1) packer build           (2) terraform apply
|                       |
v                       v
+-----------------+       +-----------------+
| Golden Image    |-----> | VM on vSphere   |
| (vSphere Template) |       | or Azure        |
+-----------------+       +-----------------+


### **Usage**

#### **Step 1: Build the Golden Image with Packer**

This step creates the standardized VM template for VMware.

1.  **Configure:** Update `packer-vmware.json` with your vSphere connection details and desired VM settings.
2.  **Build:** Run the build command to create the image. This will connect to your vCenter, create a temporary VM, provision it, and save it as a template.
    ```bash
    packer build packer-vmware.json
    ```

#### **Step 2: Deploy the Infrastructure with Terraform**

Choose the provider you want to deploy to.

**Option A: Deploy to VMware vSphere**

1.  **Configure:** Update `terraform-vmware.tfvars` with your vSphere credentials and the name of the template created by Packer.
2.  **Initialize:** Run `terraform init`.
3.  **Deploy:** Run `terraform apply`. Terraform will connect to vSphere and deploy a new VM from your golden image.
    ```bash
    terraform init
    terraform apply --auto-approve
    ```

**Option B: Deploy to Microsoft Azure**

1.  **Configure:** Update `packer-azure.json` with your Azure credentials.
2.  **Build:** Run `packer build packer-azure.json`. This will create a Managed Image in your Azure subscription.
    ```bash
    packer build packer-azure.json
    ```
3.  **Deploy:** Update `terraform-azure.tfvars` and run the Terraform commands to deploy a VM from the image.
    ```bash
    terraform init
    terraform apply --auto-approve
    ```

### **License**

This project is licensed under the MIT License.

### **Contact**

For any questions or feedback, feel free to contact me:
* **Email:** fird43@gmail.com
* **LinkedIn:**www.linkedin.com/in/mdfirdausali>
