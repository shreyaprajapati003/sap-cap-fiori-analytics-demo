# sap-cap-fiori-analytics-demo
A SAP Business Application Studio project using CAPM backend and Fiori Analytical template frontend, deployed for demo and learning purposes.


# SAP CAP + Fiori Analytical Application

This repository contains an application built in SAP Business Application Studio (BAS) with a CAPM backend and a Fiori Analytical template frontend.  
It demonstrates CDS modeling, OData service exposure, and analytical dashboards with Fiori elements.
---
## Table of Contents
- Features
- Project Structure
- Prerequisites
- Clone and Run
- Deployment
- Screenshots
- Contributing
- License
---
## Features
- CAPM backend with CDS models and Node.js services
- Fiori Analytical template UI for reporting
- Runs locally or deploys to SAP BTP
---
## Project Structure
- /srv → CAPM service layer (CDS, Node.js)
- /db → Database models
- /app → Fiori Analytical template frontend
- /package.json → Node.js dependencies
- /mta.yaml → Deployment descriptor (if using MTA)
---
## Prerequisites
- Node.js (>= 16.x recommended)
- @sap/cds CLI (npm install -g @sap/cds-dk)
- Git
- SAP Business Application Studio or VS Code with CDS plugin
---
## Clone and Run
1. Clone the repository:
   git clone https://github.com/<your-username>/<repo-name>.git
   cd <repo-name>
2. Install dependencies:
   npm install
3. Start CAP server:
   cds watch
4. Open in browser:
   - Backend services → http://localhost:4004
   - Fiori Analytical app → navigate via the CAP service catalog
---
## Deployment (SAP BTP)
1. Log in to Cloud Foundry:
   cf login
2. Push the app:
   cf push
3. Access the deployed app via your SAP BTP subaccount.
---

## Screenshots
<img width="1295" height="647" alt="image" src="https://github.com/user-attachments/assets/3222f442-8f54-47e8-a1b1-b3edabe44708" />
