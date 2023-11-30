# AutoHub Reviews

## Introduction
AutoHub Reviews is a cutting-edge web application designed for a national car dealership to provide a centralized database of dealership reviews. This platform allows customers to look up different branches by state and view or post reviews, enhancing transparency and trust in the dealership.

## Solution Architecture
The AutoHub Reviews application is built using a combination of technologies for a seamless user experience:

- **User Interface:** Users interact with the application through a web browser, engaging with the Django-based frontend.
- **User Authentication:** The Django application manages user authentication, with SQLite as the persistence layer.
- **Data Storage:**
  - **SQLite Database:** Stores essential data like Car Make and Car Model.
  - **Cloudant Database:** A NoSQL document-based database used for storing dealership information and customer reviews.
- **Backend Processing:**
  - **IBM Cloud Functions:** These functions interface with the Cloudant database for operations like retrieving dealerships, fetching reviews, and posting new reviews.
  - **Django and Proxy Services:** The Django application communicates with IBM Cloud Functions through a set of proxy services.

## Key Features
- **Branch Lookup by State:** Users can search for dealership branches based on their state.
- **Customer Reviews:** Facility to read and post reviews for various branches.
- **User Accounts:** Allows customers to create accounts for adding and managing reviews.
- **Review Analysis:** Incorporates IBM NLU Watson Service for advanced analysis of customer feedback.
- **Robust Backend:** Utilizes Django for backend development.
- **Cloud-Based Solutions:** Uses IBM Cloudant for database management and IBM Cloud Functions for backend processes.

## Installation Instructions
[Provide detailed steps on how to install or set up your project.]

## Usage Instructions
[Explain how to use the project once installed, including any commands or interfaces.]

## Contribution Guidelines
[Information for developers who want to contribute to your project.]

## License Information
[Details about the project's license.]

## Contact Information
[How to reach out for support or queries.]

## Version History
[Document the version history and any major updates.]