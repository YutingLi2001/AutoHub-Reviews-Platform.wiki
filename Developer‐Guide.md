# AutoHub Reviews Project Wiki - Developer Guide

---

## Setting Up the Project Environment Locally

### Forking the Repository:
1. **Navigate to [AutoHub Reviews on GitHub](https://github.com/YutingLi2001/AutoHub-Reviews-Platform).**
2. **Create a Fork:** Click the 'Fork' button at the top right to create a copy of the repository in your GitHub account.

### Cloning the Repository:
1. **Open Terminal/Command Prompt.**
2. **Clone Locally:** Execute:
   ```
   git clone https://github.com/YutingLi2001/AutoHub-Reviews-Platform
   ```

### Setting Up an IDE (e.g., Visual Studio Code):
1. **Install Visual Studio Code (VS Code):** Download from [Visual Studio Code](https://code.visualstudio.com/) if not already installed.
2. **Open the Project in VS Code:**
   - Launch VS Code.
   - Go to ‘File’ > ‘Open Folder’. Select the cloned `AutoHub-Reviews-Platform` folder.
3. **Access the Integrated Terminal:** Use ‘View’ > ‘Terminal’ or `Ctrl+``.

### Installing Dependencies:
1. **Navigate to Project Directory in Terminal:**
   ```
   cd AutoHub-Reviews-Platform
   ```
2. **Install Dependencies:**
   ```
   python3 -m pip install -U -r requirements.txt
   ```

### Setting Up the Database:
1. **Access Server Directory:**
   ```
   cd server/
   ```
2. **Apply Database Migrations:**
   ```
   python3 manage.py makemigrations
   python3 manage.py migrate
   ```

### Running the Server:
1. **Start Server:**
   ```
   python3 manage.py runserver
   ```
2. **Access Application:** Open `http://localhost:8000/djangoapp/` in a browser.

### Creating a Superuser:
1. **Create Superuser Account:** In the terminal, execute:
   ```
   python3 manage.py createsuperuser
   ```
2. **Follow Prompts** to set up the account.
3. **Access Admin Panel:** Go to `http://localhost:8000/admin`.

---

## Containerization and Deployment Guide using IBM Cloud

### Prerequisites:
- Docker and Kubernetes should be installed on your system.
- IBM Cloud CLI should be installed and configured.

### General Steps:

1. **Set the Namespace:**
   - Get IBM Cloud Container Registry namespace:
     ```
     ibmcloud cr namespaces
     ```
   - Set namespace as environment variable (replace `your-namespace`):
     ```
     MY_NAMESPACE=your-namespace
     ```
   - Verify the variable:
     ```
     echo $MY_NAMESPACE
     ```

2. **Build Docker Image:**
   - Go to Dockerfile directory.
   - Build image:
     ```
     docker build -t us.icr.io/$MY_NAMESPACE/dealership .
     ```

3. **Push Image to IBM Cloud Container Registry:**
   - Push image:
     ```
     docker push us.icr.io/$MY_NAMESPACE/dealership
     ```

4. **Deploy with Kubernetes:**
   - Apply deployment configuration:
     ```
     kubectl apply -f deployment.yaml
     ```

5. **Port Forwarding:**
   - Forward port for local access:
     ```
     kubectl port-forward deployment.apps/dealership 8000:8000
     ```
   - Access app at `http://localhost:8000`.

### Platform-Specific Notes:

#### Linux:
- Commands should work in most Linux distributions.
- Use a terminal emulator for execution.

#### Windows:
- Prefer PowerShell or Windows Subsystem for Linux (WSL).
- Replace single quotes with double quotes in PowerShell.

#### macOS:
- Use macOS terminal for commands.
- Ensure Docker Desktop for Mac is installed.

### Additional Tips:
- Use `sudo` for Docker commands if facing permission issues, especially on Linux.
- Confirm Kubernetes context is correctly set for multiple clusters.
- Ensure `deployment.yaml` is configured with the correct image URL and settings.



