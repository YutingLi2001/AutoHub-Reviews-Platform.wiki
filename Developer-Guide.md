# Developer Guide for AutoHub Reviews Platform
---


# APP Installation
## Setting Up the Project Environment Locally

This guide provides step-by-step instructions for setting up the AutoHub Reviews Platform project environment on your local machine. 

### Forking the Repository:
1. **Visit the Repository:** Go to [AutoHub Reviews on GitHub](https://github.com/YutingLi2001/AutoHub-Reviews-Platform).
2. **Create Your Fork:** Click the 'Fork' button in the upper right corner to fork the repository into your GitHub account.

### Cloning the Repository:
1. **Prepare Your Local Environment:** Open your Terminal (macOS/Linux) or Command Prompt (Windows).
2. **Clone the Repository:** Run the following command:
   ```bash
   git clone https://github.com/YutingLi2001/AutoHub-Reviews-Platform
   ```

### Setting Up an Integrated Development Environment (IDE):
1. **Install Visual Studio Code:** If you haven't already, download VS Code from [here](https://code.visualstudio.com/).
2. **Open the Project:** 
   - Start VS Code.
   - Navigate to ‘File’ > ‘Open Folder’. Select the `AutoHub-Reviews-Platform` folder you cloned.
3. **Access the Terminal in VS Code:** Go to ‘View’ > ‘Terminal’ or press `Ctrl+``.

### Installing Dependencies:
1. **Move to the Project Directory:** In your terminal, navigate to the project folder:
   ```bash
   cd AutoHub-Reviews-Platform/server
   ```
2. **Install Required Packages:** Execute the following command:
   ```bash
   python3 -m pip install -U -r requirements.txt
   ```
   This will install packages like Django, Pillow, gunicorn, and various IBM libraries listed in `requirements.txt`.

### Running the Server:
1. **Launch the Server:** Use this command:
   ```bash
   python3 manage.py runserver
   ```
2. **Access the Web Application:** Open your browser and visit `http://localhost:8000/djangoapp/`. Remember to append `/djangoapp` at the end of the URL.




## Containerization and Deployment Guide using IBM Cloud

### Prerequisites:
- Docker and Kubernetes should be installed on your system.
- IBM Cloud CLI should be installed and configured.

### General Steps:

1. **Set the Namespace:**
get your name space:
echo $MY_NAMESPACE
   MY_NAMESPACE=$(ibmcloud cr namespaces | grep sn-labs-)


2. **Build Docker Image:**

Perform a docker build with the Dockerfile in the current directory; this process might take up to few minutes

docker build -t us.icr.io/$MY_NAMESPACE/dealership .

when it's done, the terminal will notify you that the image is successfully built and tagged

Next, push the image to the container registry:

docker push us.icr.io/$MY_NAMESPACE/dealership

again, when it's done the terminal shall shown as below: 

You can check all your ibmcloud image using the command 
ibmcloud cr images
At this step, your dealder image should be shown at the top if it is the latest image that you have created

Nest, 

Please enter your namespace in place of $MY_NAMESPACE in the deploy.yaml\



4. **Deploy with Kubernetes:**
   - Apply deployment configuration:
     ```
     kubectl apply -f deployment.yaml
     ```
you can verify your deployment status using 
kubectl get deployments

5. **Port Forwarding:**
   - Forward port for local access:
     ```
     kubectl port-forward deployment.apps/dealership 8000:8000
     ```
   - Access the app at port 8000.
again, make sure to add the 'djangoapp' at the end of the url
if everything was set up correctly, you shall see the same user interface as the local deployjment.


# APP MODIFICATION

## Database Configuration with IBM Cloudant

### Obtaining IBM Cloudant Service Credentials:
1. **Verify IAM Authentication:** Ensure your Cloudant instance uses IAM for authentication.
2. **Accessing Service Credentials:**
   - Go to your [IBM Cloud resources page](https://cloud.ibm.com/resources).
   - Find and select the Cloudant service (or create a new one at [IBM Cloudant Service](https://cloud.ibm.com/catalog/services/cloudant)).
   - Click "Service credentials" in the sidebar.
   - Create new credentials using the default options.
   - Note down the `apikey` and `url` from the created credentials.

### Creating Databases in Cloudant:
1. **Using the Cloudant Interface:** Create two non-partitioned databases named `dealerships` and `reviews`.

### Installing `couchimport` Tool:
1. **Install couchimport:** If not already installed, execute:
   ```bash
   npm install -g couchimport
   ```

### Setting Environment Variables:
1. **Configure Your Credentials:** Replace placeholders with your specific Cloudant credentials:
   ```bash
   export IAM_API_KEY="REPLACE_WITH_YOUR_APIKEY"
   export COUCH_URL="REPLACE_WITH_YOUR_URL"
   ```

### Preparing Data for Import:
1. **Navigate to Data Folder:** In your local repository, go to the `data` folder:
   ```bash
   cd cloudant/data
   ```

### Importing Data to Cloudant:
1. **Import Dealership Data:** Run the following to import data into the `dealerships` database:
   ```bash
   cat ./dealerships.json | couchimport --type "json" --jsonpath "dealerships.*" --database dealerships
   ```
2. **Import Reviews Data:** Similarly, import data into the `reviews` database:
   ```bash
   cat ./reviews.json | couchimport --type "json" --jsonpath "reviews.*" --database reviews
   ```

## User & Car Management Using Django Administration

This section covers the management of users and vehicles using Django's administration interface, along with steps to modify and migrate models.

### Extending Model Functionality
- **Location of Models:** To modify models, navigate to `server/djangoapp/models.py`.
- **After Modifications:** Once you've updated the models, you need to migrate these changes.

### Running Migrations
1. **Create Migrations:** Execute the command to generate migration files:
   ```bash
   python3 manage.py makemigrations
   ```
2. **Apply Migrations:** Run the migrations to apply changes:
   ```bash
   python3 manage.py migrate
   ```
   - **Note:** If there are errors related to model migrations, consider deleting `db.sqlite3` and rerunning the migration commands.

### Setting Up a Superuser Account
1. **Create a Superuser:** In the terminal, use this command:
   ```bash
   python3 manage.py createsuperuser
   ```
2. **Follow the On-Screen Instructions:** Set up your superuser account by following the prompts.

### Accessing the Django Admin Panel
1. **Start the Server:** Launch your server with:
   ```bash
   python3 manage.py runserver
   ```
2. **Access the Admin Panel:** Visit `http://localhost:8000/admin`. Ensure to append `/admin` to the URL.
3. **Login:** Use the superuser credentials you created to log in.
4. **Manage Users and Vehicles:** Here, you can administer user accounts and vehicle information (car makes and models). After entering information, click 'Save' to update your lists.

---

## Backend Services Using IBM Cloud

The `server/djangoapp/view.py` file contains several backend services hosted on IBM Cloud, accessed via cloud API URLs. 

### Obtaining IBM Cloudant Service Credentials
- **Verify Authentication:** Ensure Cloudant uses IAM authentication.
- **Access Credentials:**
  - Visit [IBM Cloud resources](https://cloud.ibm.com/resources).
  - Select or create a Cloudant service.
  - Click "Service credentials" and create new credentials.
  - Note down `apikey` and `url`.

### Creating Cloudant Databases
1. **Using Cloudant UI:** Create two databases: `dealerships` and `reviews`.

### Installing `couchimport`
- **Installation Command:** If not installed, run:
  ```bash
  npm install -g couchimport
  ```

### Setting Environment Variables
- **Configure Credentials:** Replace placeholders with actual credentials:
  ```bash
  export IAM_API_KEY="YOUR_APIKEY"
  export COUCH_URL="YOUR_URL"
  ```

### Importing Data into Cloudant
1. **Navigate to Data Folder:** Go to `cloudant/data` in your repository.
2. **Import Data:** Use these commands to import data:
   - For dealerships:
     ```bash
     cat ./dealerships.json | couchimport --type "json" --jsonpath "dealerships.*" --database dealerships
     ```
   - For reviews:
     ```bash
     cat ./reviews.json | couchimport --type "json" --jsonpath "reviews.*" --database reviews
     ```

### Creating Backend Services with IBM Cloud Functions
1. **Access IBM Cloud Resources:** Go to [IBM Cloud resources](https://cloud.ibm.com/resources).
2. **Create and Configure Action:**
   - In the "Functions" section, select "Actions."
   - Create a new action, providing a name and description.
   - Update the action's code to your requirements.
   - Save and test the action.
3. **Enable as Web Action:**
   - In "Endpoints," enable the action as a Web Action.
   - Note the Public and POST URLs for access.



