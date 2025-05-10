## 📌 Chatbot Deployment

<br> 

### 📝 To-Do List  

- [ ] Chroma Setup – Install and configure ChromaDB for AI-driven retrieval  
- [ ] Database Setup – Create PostgreSQL database and tables for chatbot metadata  
- [ ] VMSS Setup – Deploy Virtual Machine Scale Sets for auto-scaling  
- [ ] Test the App – Run and validate chatbot functionality

<br>

<details>
  <summary>   📌 Chroma & Database Setup   </summary>

 

### **🚀 Overview**  
This script automates **PostgreSQL database creation** and sets up **ChromaDB** for chatbot AI retrieval.  

---

```sh 
#!/bin/bash

# Check if the correct number of arguments is provided
if [ $# -ne 8 ]; then
    echo "Usage: $0 <PAT_token> <repo_url> <branch_name> <db_host> <target_db> <db_username> <db_password> <key_vault_name>"
    exit 1
fi

# Assign arguments to variables
PAT_TOKEN="$1"
REPO_URL="$2"
BRANCH_NAME="$3"
DB_HOST="$4"
TARGET_DB="$5"
DB_USERNAME="$6"
DB_PASSWORD="$7"
KEY_VAULT_NAME="$8"
REPO_NAME=$(basename "$REPO_URL" .git)
USER=$(whoami)
HOME_DIR=$(eval echo ~$USER)

# Database names
DEFAULT_DB="postgres"

# Set up PostgreSQL database
echo "Setting up database..."

# Step 1: Create the 'TARGET_DB' database
echo "Creating the $TARGET_DB database..."
psql "host=$DB_HOST port=5432 dbname=$DEFAULT_DB user=$DB_USERNAME password=$DB_PASSWORD sslmode=require" \
    -c "CREATE DATABASE $TARGET_DB;" 2>/dev/null || echo "Database '$TARGET_DB' already exists."

# Step 2: Create the 'advanced_chats_new' table in the 'TARGET_DB' database
echo "Creating the 'advanced_chats_new' table in the $TARGET_DB database..."
psql "host=$DB_HOST port=5432 dbname=$TARGET_DB user=$DB_USERNAME password=$DB_PASSWORD sslmode=require" \
    -c "CREATE TABLE IF NOT EXISTS advanced_chats (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    file_path TEXT NOT NULL,
    last_update TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    pdf_path TEXT,
    pdf_name TEXT,
    pdf_uuid TEXT
);"

echo "Database and table setup completed successfully."


# Set up Conda environment
echo "Setting up conda environment..."
source "$HOME_DIR/miniconda3/etc/profile.d/conda.sh"
if ! conda env list | grep -q "^project "; then
    conda create -y -n project python=3.11
fi

# Clone the repository
echo "Cloning repository..."
cd "$HOME_DIR"
if [ -d "$REPO_NAME" ]; then
    echo "Directory $REPO_NAME already exists. Please remove it or choose a different repository."
    exit 1
fi
export GITHUB_TOKEN="$PAT_TOKEN"
git clone -b "$BRANCH_NAME" "https://${GITHUB_TOKEN}@${REPO_URL}"
if [ $? -ne 0 ]; then
    echo "Failed to clone repository"
    exit 1
fi
cd "$REPO_NAME"

# Install requirements
echo "Installing requirements..."
if [ -f requirements.txt ]; then
    "$HOME_DIR/miniconda3/envs/project/bin/pip" install -r requirements_vm.txt
else
    echo "No requirements.txt found"
fi

sudo -u azureuser tee $HOME_DIR/$REPO_NAME/.env <<EOF
KEY_VAULT_NAME=$KEY_VAULT_NAME
EOF

# Create systemd services
echo "Creating systemd services..."
cat <<EOF | sudo tee /etc/systemd/system/chromadb.service
[Unit]
Description=ChromaDB
After=network.target

[Service]
Type=simple
User=$USER
WorkingDirectory=$HOME_DIR/$REPO_NAME
ExecStart=$HOME_DIR/miniconda3/envs/project/bin/chroma run --host 0.0.0.0 --path $HOME_DIR/$REPO_NAME/chroma_db
Restart=always

[Install]
WantedBy=multi-user.target
EOF

# Reload systemd and start services
echo "Reloading systemd and starting services..."
sudo systemctl daemon-reload
for service in chromadb ; do
    sudo systemctl enable $service
    sudo systemctl start $service
done

```
---

### **🔧 Usage**  
Run the setup with:  
```sh
bash setup_chroma.sh <PAT_token> <repo_url> <branch_name> <db_host> <target_db> <db_username> <db_password> <key_vault_name>
```

### **⚙️ Key Steps**  
✅ Creates PostgreSQL database & table for chatbot metadata  
✅ Sets up **Conda environment** and installs dependencies  
✅ Clones chatbot repository from GitHub  
✅ Configures **environment variables** for secure API access  
✅ Deploys **ChromaDB** as a systemd service  

</details>


<details>
  <summary>   📌 Backend & Frontend Setup  </summary>

  ---

### **🚀 Overview**  
This script automates the deployment of a **Backend & Frontend environment** using systemd services on a **Linux machine**. It sets up:  

```sh
#!/bin/bash
# This script sets up a Backend & Frontend environment with systemd services on a Linux machine.
# Check if the correct number of arguments is provided
if [ $# -ne 4 ]; then
    echo "Usage: $0 <PAT_token> <repo_url> <branch_name> <key_vault_name>"
    exit 1
fi

# Assign arguments to variables
PAT_TOKEN="$1"
REPO_URL="$2"
BRANCH_NAME="$3"
KEY_VAULT_NAME="$4"
REPO_NAME=$(basename "$REPO_URL" .git)
USER=$(whoami)
HOME_DIR=$(eval echo ~$USER)


# Set up Conda environment
echo "Setting up conda environment..."
source "$HOME_DIR/miniconda3/etc/profile.d/conda.sh"
if ! conda env list | grep -q "^project "; then
    conda create -y -n project python=3.11
fi

# Clone the repository
echo "Cloning repository..."
cd "$HOME_DIR"
if [ -d "$REPO_NAME" ]; then
    echo "Directory $REPO_NAME already exists. Please remove it or choose a different repository."
    exit 1
fi
export GITHUB_TOKEN="$PAT_TOKEN"
git clone -b "$BRANCH_NAME" "https://${GITHUB_TOKEN}@${REPO_URL}"
if [ $? -ne 0 ]; then
    echo "Failed to clone repository"
    exit 1
fi
cd "$REPO_NAME"

# Install requirements
echo "Installing requirements..."
if [ -f requirements.txt ]; then
    "$HOME_DIR/miniconda3/envs/project/bin/pip" install -r requirements.txt
else
    echo "No requirements.txt found"
fi

# Step 5: Create .env file in the repository directory
echo "Creating .env file..."
cat <<EOF | sudo tee $HOME_DIR/$REPO_NAME/.env
KEY_VAULT_NAME=$KEY_VAULT_NAME
EOF

# Create systemd services
echo "Creating systemd services..."

cat <<EOF | sudo tee /etc/systemd/system/backend.service
[Unit]
Description=backend
After=network.target

[Service]
Type=simple
User=$USER
WorkingDirectory=$HOME_DIR/$REPO_NAME
ExecStart=$HOME_DIR/miniconda3/envs/project/bin/uvicorn backend:app --reload --port 5000
Restart=always

[Install]
WantedBy=multi-user.target
EOF

cat <<EOF | sudo tee /etc/systemd/system/frontend.service
[Unit]
Description=Streamlit
After=network.target

[Service]
Type=simple
User=$USER
WorkingDirectory=$HOME_DIR/$REPO_NAME
ExecStart=$HOME_DIR/miniconda3/envs/project/bin/streamlit run chatbot.py
Restart=always

[Install]
WantedBy=multi-user.target
EOF

# Reload systemd and start services
echo "Reloading systemd and starting services..."
sudo systemctl daemon-reload
for service in backend frontend; do
    sudo systemctl enable $service
    sudo systemctl start $service
done

echo "Setup completed successfully"

```





✅ **Conda environment** for dependency management  
✅ **GitHub repository cloning** for application setup  
✅ **Systemd services** for **backend (FastAPI)** & **frontend (Streamlit)**  

---

### **🛠 Usage**  
Run the setup with:  
```sh
bash setup_backend_frontend.sh <PAT_token> <repo_url> <branch_name> <db_host> <target_db> <db_username> <db_password>
```

---

### **⚙️ Key Steps**  

 #### ✅ **Conda Environment Configuration**  
- Checks if **Python 3.11** environment exists, creates if missing.  
- Installs required dependencies from **`requirements.txt`**.  

#### ✅ **Repository Cloning & Environment Variables**  
- Clones the **chatbot repository** securely using GitHub PAT.  
- Creates `.env` file for **API keys & database configuration**.  

#### ✅ **Systemd Services Deployment**  
- **Backend (`FastAPI`):** Runs chatbot API using **Uvicorn** on port `5000`.  
- **Frontend (`Streamlit`):** Deploys chatbot interface.  

</details>


---

## Having Issues?  

If you're facing problems during the setup, check the [[Troubleshooting & Error Handling]] for solutions to common errors and fixes.
