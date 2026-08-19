# Leave Tracker CRM Application

A Salesforce-based Leave Tracker application built using **Lightning Web Components (LWC) and Apex** to manage employee leave requests within Salesforce.

The application provides separate interfaces for employees and managers, allowing employees to submit and track their leave requests while enabling managers to review and manage submitted requests.

## Features

* Apply for leave
* View and track submitted leave requests
* Display leave request status
* Manager-side leave request management
* Approve/reject leave requests
* Custom validation for leave requests
* Responsive Lightning Web Component interface
* Salesforce data handling through Apex
* Client-server communication between LWC and Apex

## Application Workflow

```text
Employee
   │
   ▼
My Leaves
   │
   ▼
Add Leave Request
   │
   ├── Start Date
   ├── End Date
   └── Reason
   │
   ▼
Validation
   │
   ▼
Leave Request
   │
   ▼
Manager
   │
   ├── Approve
   │
   └── Reject
   │
   ▼
Updated Leave Status
```

## Application Modules

### My Leaves

The **My Leaves** interface allows employees to view their leave requests and submit new requests.

Users can provide information such as:

* Leave start date
* Leave end date
* Reason for leave
* Leave request status
* Manager comments

### Leave Requests

The **Leave Requests** interface provides the manager-side view for reviewing submitted leave requests.

Managers can review pending requests and take appropriate action on them.

The leave status is updated based on the manager's decision.

## Validation

Custom validation is implemented to prevent invalid leave requests from being submitted.

For example, the leave dates are validated so that the request contains a valid date range.

Validation is handled as part of the LWC application flow before the request is processed.

## Salesforce Technologies

### Lightning Web Components

LWC is used to build the application's user interface and handle user interactions.

The project demonstrates:

* LWC decorators
* Component communication
* Event handling
* Salesforce base components
* Lightning Data Service
* Wire adapters
* Imperative Apex calls
* Conditional rendering
* Custom validation

### Apex

Apex is used for server-side processing and interaction with Salesforce data.

The LWC components communicate with Apex methods when server-side data retrieval or processing is required.

### SOQL

SOQL is used to retrieve the required Salesforce records for the application.

## Architecture

```text
Lightning Web Components
          │
          ├── User Interaction
          │
          ├── Validation
          │
          ├── Lightning Data Service
          │
          └── Apex Calls
                    │
                    ▼
                  Apex
                    │
                    ▼
              Salesforce Data
```

## Technologies Used

* Salesforce Platform
* Lightning Web Components (LWC)
* Apex
* SOQL
* JavaScript
* Lightning Data Service
* Salesforce Lightning Base Components
* Salesforce DX / Salesforce CLI

## Project Structure

```text
leave-tracker-crm/
│
├── force-app/
│   └── main/
│       └── default/
│           ├── classes/
│           ├── lwc/
│           ├── objects/
│           └── ...
│
├── config/
│
├── sfdx-project.json
│
├── .gitignore
│
└── README.md
```

## Learning Outcomes

This project demonstrates practical Salesforce development concepts including:

* Building Lightning Web Components
* Communicating between LWC components
* Handling events in LWC
* Using Salesforce base components
* Working with Lightning Data Service
* Retrieving Salesforce data using wire adapters
* Calling Apex from LWC
* Performing client-side validation
* Working with SOQL
* Building a Salesforce application using Salesforce DX

## Deployment

Clone the repository:

```bash
git clone https://github.com/<your-username>/<your-repository>.git
cd <your-repository>
```

Authenticate with a Salesforce org:

```bash
sf org login web
```

Deploy the source:

```bash
sf project deploy start --source-dir force-app
```

