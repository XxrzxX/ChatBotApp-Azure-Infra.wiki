## 📌 Infrastructure Setup with Terraform

### 🛠 Prerequisites
Before you begin, ensure you have:
- Terraform installed on your system
- Azure Subscription with necessary permissions
- Azure CLI authenticated
- Ansible installed (for configuration management)
- GitHub Actions enabled (for automation)

### 🚀 Setting Up the Infrastructure
Follow these steps to initialize and deploy your Terraform-managed cloud environment:

1️⃣ Clone the Repository
```sh
git clone https://github.com/XxrzxX/ChatBotApp-Azure-Infra
cd ChatBotApp-Azure-Infra
```


2️⃣ Initialize Terraform
```sh
cd Terraform 
terraform init
```
This downloads and configures Terraform providers required for deployment.

3️⃣ Validate Configuration
```sh
terraform validate
```
Ensures your Terraform syntax and configurations are error-free.

4️⃣ Plan Deployment
```sh
terraform plan
```
Generates an execution plan, showing all changes Terraform will apply.

5️⃣ Apply Infrastructure Changes
```sh 
terraform apply -auto-approve
```

Creates or updates the cloud resources as defined in your configuration.

6️⃣ Verify Resources

After successful deployment, confirm the infrastructure using Azure CLI:
```sh
az resource list --resource-group <your-resource-group>
```

### 📊 Infrastructure Overview

Refer to the Brainboard-generated illustration for a visual representation of the architecture: ➡ [Terraform Infrastructure](https://github.com/XxrzxX/ChatBotApp-Azure-Infra/blob/main/Images/terraform.png)
  </a>
</p>

#### Terraform Architecture

This setup includes:

✅ VM - For Chroma & RAG Chatbot <br>
✅ VMSS – Auto-scaling virtual machines <br>
✅ Networking – VNet, Subnets, NSGs <br>
✅ Storage – Blob storage & managed disks & database <br>
✅ Security – IAM roles, Key Vault integration <br>

🔗 Additional Resources
- Terraform Module Breakdown – Detailed explanation of each module [[ 🧱 Terraform Module Structure]]  
- CI/CD Integration – Automating deployment using GitHub Actions [[ 📝 CI/CD with GitHub Actions]]  
- Troubleshooting Guide – Common issues and solutions [[ 🩹 Troubleshooting & Error Handling]] 