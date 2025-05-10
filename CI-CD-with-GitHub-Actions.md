# **📝 CI/CD with GitHub Actions**  

### **🚀 Overview**  
This pipeline automates the **Continuous Integration (CI)** and **Continuous Deployment (CD)** process for the chatbot project using **GitHub Actions**.  

##  GitHub Actions CI/CD Scrip 
```yaml
name: Python App CI/CD Pipeline with Direct Deployment

on:
  push:
    branches:
      - main

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
    # Checkout the repository
    - name: Checkout code
      uses: actions/checkout@v4

    # Set up Python environment
    - name: Set up Python
      uses: actions/setup-python@v5
      with:
        python-version: '3.11'
        cache: 'pip' # caching pip dependencies
    - run: |
        pip install -r requirements.txt

    # Run tests (Placeholder for actual tests)
    - name: Run tests
      run: |
        echo "Run tests"

    # Azure Login using GitHub Secrets
    - name: Azure Login
      uses: azure/login@v2.2.0
      with:
        creds: ${{ secrets.AZURE_CREDENTIALS }}

    # Execute the Update Script on the VM
    - name: Deploy to Azure VMSS
      run: |
        az vmss extension set \
          --resource-group ${{ secrets.RESOURCE_GROUP }} \
          --vmss-name ${{ secrets.VMSS_NAME }} \
          --name CustomScript \
          --force-update \
          --publisher Microsoft.Azure.Extensions \
          --settings '{"fileUris": []}' \
          --protected-settings '{"commandToExecute": "export GITHUB_TOKEN=${{ secrets.TOKEN }} && sudo -u azureuser bash /home/azureuser/Chatbot-Project-Terraform/update_app.sh"}'


```



### **🔧 Workflow Summary**  
- **Triggered on `push` events to `main`** branch  
- **Builds & tests the Python application**  
- **Authenticates with Azure using GitHub Secrets**  
- **Deploys updates directly to Azure VMSS**  

---


### **📂 Workflow Configuration**  

#### ✅ **Step 1: Repository Checkout**  
Pulls the latest code to ensure all updates are included:  
```yaml
- name: Checkout code
  uses: actions/checkout@v4
```

#### ✅ **Step 2: Setup Python Environment**  
Installs dependencies and caches packages for faster execution:  
```yaml
- name: Set up Python
  uses: actions/setup-python@v5
  with:
    python-version: '3.11'
    cache: 'pip'
- run: |
    pip install -r requirements.txt
```

#### ✅ **Step 3: Run Tests**  
Executes unit tests (can be expanded with actual test cases):  
```yaml
- name: Run tests
  run: |
    echo "Run tests"
```

#### ✅ **Step 4: Azure Authentication**  
Logs into Azure using **GitHub Secrets** for secure authentication:  
```yaml
- name: Azure Login
  uses: azure/login@v2.2.0
  with:
    creds: ${{ secrets.AZURE_CREDENTIALS }}
```

#### ✅ **Step 5: Deploy to Azure VMSS**  
Executes a script directly on Azure VMSS to **update the chatbot application**:  
```yaml
- name: Deploy to Azure VMSS
  run: |
    az vmss extension set \
      --resource-group ${{ secrets.RESOURCE_GROUP }} \
      --vmss-name ${{ secrets.VMSS_NAME }} \
      --name CustomScript \
      --force-update \
      --publisher Microsoft.Azure.Extensions \
      --settings '{"fileUris": []}' \
      --protected-settings '{"commandToExecute": "export GITHUB_TOKEN=${{ secrets.TOKEN }} && sudo -u azureuser bash /home/azureuser/Chatbot-Project-Terraform/update_app.sh"}'
```

---

### **🔗 Additional Resources**  
- **[GitHub Secrets Guide](https://docs.github.com/en/rest/authentication/keeping-your-api-credentials-secure?apiVersion=2022-11-28)** – Secure credentials management  
- **[Scaling Deployment](https://turbo360.com/blog/azure-vm-autoscaling)** – Optimizing VMSS auto-scaling
- **[[Troubleshooting & Error Handling]]** – Resolving common CI/CD issues   


