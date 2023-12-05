# Developer Guide for AutoHub Reviews Platform

---

## Setting Up the AutoHub Reviews Platform Locally

This guide details the process of establishing the AutoHub Reviews Platform environment on your local system.

### Repository Forking Process:
1. **Repository Access:** Visit [AutoHub Reviews on GitHub](https://github.com/YutingLi2001/AutoHub-Reviews-Platform).
2. **Fork Creation:** Click 'Fork' in the top-right corner to fork the repository into your account.

### Repository Cloning:
1. **Local Environment Preparation:** Open Terminal (macOS/Linux) or Command Prompt (Windows).
2. **Repository Cloning Command:** Execute:
   ```bash
   git clone https://github.com/YutingLi2001/AutoHub-Reviews-Platform
   ```

### Integrated Development Environment Setup:
1. **Visual Studio Code Installation:** Download from [here](https://code.visualstudio.com/) if not installed.
2. **Project Opening:**
   - Launch VS Code.
   - Go to ‘File’ > ‘Open Folder’. Choose `AutoHub-Reviews-Platform` folder.
3. **Terminal Access in VS Code:** Select ‘View’ > ‘Terminal’ or press `Ctrl+``.

### Dependencies Installation:
1. **Project Directory Navigation:** In the terminal, move to the project folder:
   ```bash
   cd AutoHub-Reviews-Platform/server
   ```
2. **Package Installation Command:** Run:
   ```bash
   python3 -m pip install -U -r requirements.txt
   ```
   Installs Django, Pillow, gunicorn, and IBM-specific libraries from `requirements.txt`.

### Executing Migrations
1. **Migrations Generation:** Use this command to create migration files:
   ```bash
   python3 manage.py makemigrations djangoapp
   ```
2. **Applying Migrations:** Implement the changes with:
   ```bash
   python3 manage.py migrate
   ```
   - **Note:** Resolve model migration errors by deleting `db.sqlite3` and rerunning migrations.

### Server Launch:
1. **Server Start Command:**
   ```bash
   python3 manage.py runserver
   ```
2. **Web Application Access:** Open a browser and go to `http://localhost:8000/djangoapp/`.

---

## Containerization & Deployment with IBM Cloud

### Preliminary Requirements:
- Ensure Docker and Kubernetes are installed.
- IBM Cloud CLI must be installed and configured.

### Deployment Steps:

1. **Namespace Setting:**
   - Retrieve your namespace:
     ```bash
     echo $MY_NAMESPACE
     MY_NAMESPACE=$(ibmcloud cr namespaces | grep sn-labs-)
     ```

2. **Docker Image Building:**
   - Build Docker image using Dockerfile:
     ```bash
     docker build -t us.icr.io/$MY_NAMESPACE/dealership .
     ```
   - Push the built image to the container registry:
     ```bash
     docker push us.icr.io/$MY_NAMESPACE/dealership
     ```
   - Verify IBM Cloud images:
     ```bash
     ibmcloud cr images
     ```
   - Update `$MY_NAMESPACE` in `deploy.yaml` with your namespace.

4. **Kubernetes Deployment:**
   - Apply deployment configuration:
     ```bash
     kubectl apply -f deployment.yaml
     ```
   - Check deployment status:
     ```bash
     kubectl get deployments
     ```

5. **Port Forwarding Setup:**
   - Execute port forwarding:
     ```bash
     kubectl port-forward deployment.apps/dealership 8000:8000
     ```
   - Application should be accessible on port 8000. Add 'djangoapp' to the URL.
   - The interface should match the local deployment if correctly set up.

---

# APP MODIFICATION

## Managing Users & Cars via Django Admin Interface

This section outlines how to manage users and vehicles through Django's admin interface. It includes instructions for modifying and migrating models.

### Enhancing Model Capabilities
- **Model Location:** Navigate to `server/djangoapp/models.py` for model modifications.
- **Post-Modification Steps:** Post updates, conduct migrations to apply changes.

### Executing Migrations
1. **Migrations Generation:** Use this command to create migration files:
   ```bash
   python3 manage.py makemigrations djangoapp
   ```
2. **Applying Migrations:** Implement the changes with:
   ```bash
   python3 manage.py migrate
   ```
   - **Note:** Resolve model migration errors by deleting `db.sqlite3` and rerunning migrations.

### Superuser Account Setup
1. **Superuser Creation:** Utilize the following command in the terminal:
   ```bash
   python3 manage.py createsuperuser
   ```
2. **Completion of Setup:** Follow prompts to finalize your superuser account.

### Django Admin Panel Access
1. **Server Launch:** Start the server using:
   ```bash
   python3 manage.py runserver
   ```
2. **Admin Panel Entry:** Navigate to `http://localhost:8000/admin` (append `/admin` to the URL).
3. **Login Process:** Enter using your superuser credentials.
4. **Users & Vehicles Management:** Manage user accounts and vehicle details (makes and models), saving changes with 'Save'.

---

## Backend Operations on IBM Cloud

The `server/djangoapp/view.py` file includes backend services hosted on IBM Cloud, accessible via cloud API URLs. These services, created with FaaS (Function-as-a-Service), can be extended following the provided guide.

### IBM Cloudant Service Credentials Acquisition
- **Authentication Confirmation:** Verify that Cloudant employs IAM authentication.
- **Credential Retrieval:**
  - Visit the [IBM Cloud resources page](https://cloud.ibm.com/resources).
  - Choose or establish a Cloudant service.
  - Opt for "Service credentials" and generate new ones.
  - Record the `apikey` and `url`.

## IBM Cloudant Database Setup

For this project, IBM Cloudant handles all database operations.

### IBM Cloudant Service Credentials:
1. **Service Credential Access:**
   - Visit the [IBM Cloud resources page](https://cloud.ibm.com/resources).
   - Select or create a Cloudant service at [IBM Cloudant Service](https://cloud.ibm.com/catalog/services/cloudant).
   - Choose "Service credentials" and produce new ones.
   - Note the `apikey` and `url`.

### Cloudant Databases Creation:
1. **Database Formation:** Establish two non-partitioned databases, `dealerships` and `reviews`.

### `couchimport` Tool Installation:
1. **couchimport Setup:** If not installed, run:
   ```bash
   npm install -g couchimport
   ```

### Environment Variable Configuration:
1. **Credentials Setup:** Replace placeholders with your Cloudant details:
   ```bash
   export IAM_API_KEY="REPLACE_WITH_YOUR_APIKEY"
   export COUCH_URL="REPLACE_WITH_YOUR_URL"
   ```

### Data Preparation for Import:
1. **Data Directory Navigation:** Access the `data` folder in your repository:
   ```bash
   cd cloudant/data
   ```

### Data Import to Cloudant:
1. **Dealership Data Import:** Execute below for the `dealerships` database:
   ```bash
   cat ./dealerships.json | couchimport --type "json" --jsonpath "dealerships.*" --database dealerships
   ```
2. **Reviews Data Import:** For the `reviews` database:
   ```bash
   cat ./reviews.json | couchimport --type "json" --jsonpath "reviews.*" --database reviews
   ```

For database modification and deletion in IBM Cloudant, refer to the following instructions:

### Modifying Cloudant Database Data:

1. **Document Updates:**
   - Retrieve, modify, and re-save the document for updates. Include the `_rev` (revision) field.
   - Use Cloudant dashboard or API for fetch, edit, and save operations.
   - Update API Call Example:
     ```bash
     curl -X PUT $COUCH_URL/dealerships/<DOCUMENT_ID> \
     -H "Content-Type: application/json" \
     -d '{"_id": "<DOCUMENT_ID>", "_rev": "<REVISION_ID>", "modified_field": "new_value"}'
     ```
   - Substitute `<DOCUMENT_ID>`, `<REVISION_ID>`, and data as needed.

2. **Document Addition:**
   - Add documents using the POST method.
   - Document Addition API Call Example:
     ```bash
     curl -X POST $COUCH_URL/dealerships \
     -H "Content-Type: application/json" \
    

 -d '{"new_field": "value"}'
     ```

### Data or Database Deletion:

1. **Document Deletion:**
   - Deletion requires `_id` and `_rev`.
   - Deletion API Call Format:
     ```bash
     curl -X DELETE $COUCH_URL/dealerships/<DOCUMENT_ID>?rev=<REVISION_ID>
     ```
   - Replace `<DOCUMENT_ID>` and `<REVISION_ID>` accordingly.

2. **Database Removal:**
   - Use the DELETE method for database elimination.
   - Irreversible Action Alert: This deletes all database data.
   - Database Deletion API Call Example:
     ```bash
     curl -X DELETE $COUCH_URL/dealerships
     ```
   - Change `dealerships` to the targeted database.

### Cautionary Notes:

- Verify permissions and rights before executing these operations.
- Exercise caution with delete operations; database deletions are irreversible.
- Consider the IBM Cloudant dashboard for a more graphical approach.

Replace placeholders like `$COUCH_URL`, `<DOCUMENT_ID>`, and `<REVISION_ID>` with your specific Cloudant details and document information.