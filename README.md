## Hi there 👋

<# Multi-Cloud VM Deployment Pipeline


[![Packer](https://img.shields.io/badge/Build-Packer-orange.svg)](https://www.packer.io/)
[![Terraform](https://img.shields.io/badge/Provision-Terraform-7B42BC.svg)](https://www.terraform.io/)
[![Ansible](https://img.shields.io/badge/Configure-Ansible-red.svg)](https://www.ansible.com/)
[![VMware](https://img.shields.io/badge/Platform-VMware-blue.svg)](https://www.vmware.com/)
[![Azure](https://img.shields.io/badge/Platform-Azure-0078D4.svg)](https://azure.microsoft.com/)

An end-to-end automated pipeline for building, provisioning, and configuring a standardized web server application. This project uses a full IaC stack to ensure consistency, security, and repeatability for deployments across on-premises (VMware) and public cloud (Azure) environments.

### **Core Technologies**

- **Packer:** Builds a standardized, pre-hardened VM image with a base OS and essential packages.
- **Terraform:** Manages the provisioning of virtual machine resources, using the image created by Packer.
- **Ansible:** Configures the deployed VM by installing the web server software (e.g., Apache/Nginx) and managing services.
- **VMware vSphere:** The on-premises virtualization platform for deploying and managing VMs.
- **Microsoft Azure:** The public cloud environment for provisioning cloud-based infrastructure.

### **Workflow**

The pipeline is separated into three distinct, automated stages: **Build**, **Provisioning**, and **Configuration**.

+---------------+        +------------------+        +-----------------+
|   1. Build    |------->|   2. Provision   |------->| 3. Configuration|
+---------------+        +------------------+        +-----------------+
|   (Packer)    |        |    (Terraform)   |        |    (Ansible)    |
+---------------+        +------------------+        +-----------------+
|   - Builds a  |        |  - Deploys VM from|        | - Installs and  |
|     golden OS |        |    golden image  |        |   configures    |
|     image     |        |  - Sets up networking|      |   web server    |
|               |        |  - Manages firewall |        | - Manages users |
+---------------+        +------------------+        +-----------------+

### **Usage**

#### **Stage 1: Build a Golden Image with Packer**

This step creates a standardized OS template for either VMware or Azure.

1.  **Configure:** Update either `packer-vmware.json` or `packer-azure.json` with your credentials and build parameters.
2.  **Build:** Run the build command for your chosen platform. This will create a VM template (on vSphere) or a Managed Image (on Azure).
    ```bash
    packer build packer-vmware.json
    # OR
    packer build packer-azure.json
    ```

#### **Stage 2: Provision a VM with Terraform**

Choose the cloud provider you want to deploy to.

1.  **Configure:** Update the `terraform/variables.tf` file with the name of the image created in Stage 1.
2.  **Initialize:** Run `terraform init` to download the necessary providers.
3.  **Deploy:** Run `terraform apply` to provision the VM and all associated resources (networking, etc.).
    ```bash
    cd terraform/vmware  # OR cd terraform/azure
    terraform init
    terraform apply --auto-approve
    ```

#### **Stage 3: Configure the VM with Ansible**

This step uses Ansible to install the web server on the newly provisioned VM.

1.  **Inventory:** Terraform will automatically output the IP address of the new VM. Update the `ansible/inventory` file with this IP address.
2.  **Run Playbook:** Run the Ansible playbook to configure the web server.
    ```bash
    cd ansible
    ansible-playbook -i inventory webserver.yml
    ```

### **License**

This project is licensed under the MIT License.

### **Contact**

For any questions or feedback, feel free to contact me:
* **Email:** fird43@gmail.com
* **LinkedIn:**www.linkedin.com/in/mdfirdausali>
