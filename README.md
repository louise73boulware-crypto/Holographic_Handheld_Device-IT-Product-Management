# Holographic Handheld Device (HHD) - IT Product Management

This repository serves as the central hub for the IT Product Management lifecycle, configuration tracking, and ServiceNow application development for the **Hographic Handheld Device (HHD)** project.

By leveraging ServiceNow's native source control integration, this project bridges the gap between structured IT product management milestones and agile, low-code/no-code application development.

## 🚀 Project Overview

The HHD project focuses on managing the implementation, integration, and lifecycle of holographic handheld technical assets. This repository tracks configuration files, system properties, and properties linked to a ServiceNow Personal Developer Instance (PDI), ensuring that all development aligns with product management roadmap objectives.

### Key Features Under Management

* **ServiceNow Integration:** Connected directly to a ServiceNow instance using source control capabilities (`sn_source_control.properties`).
* **Workflow Automation:** Tracking of Flow Designer configurations and Integration Hub components for device lifecycle events.
* **Source Control Management:** Seamless branching, merging, and version history tracking directly tied to application development scopes.

---

## 📂 Repository Structure

* **`sn_source_control.properties`**: Contains the critical configuration metadata linking this GitHub repository to the ServiceNow instance source control application scope.
* **`README.md`**: Project documentation and overview (this file).
* **`[Scoped Application Files]`**: (Automatically populated upon instance sync) XML payloads representing system tables, business rules, flows, and forms tied to the HHD application scope.

---

## 🛠 Setup & ServiceNow Integration

To link this repository to your ServiceNow Personal Developer Instance (PDI) or corporate sub-production environment:

1. **Verify Credentials:** Ensure you have your GitHub Personal Access Token (PAT) with `repo` permissions ready.
2. **Open Studio:** In your ServiceNow instance, navigate to **System Applications > Studio**.
3. **Import from Source Control:**
* Click **Import Application from Source Control**.
* Enter the Git URL: `https://github.com/louise73boulware-crypto/Holographic_Handheld_Device-IT-Product-Management.git`
* Provide your GitHub username and PAT.
* Select the `main` branch.


4. **Develop & Commit:** Use ServiceNow Studio to create or modify components, then use the **Source Control > Commit Changes** menu to push updates back to this repository.

---

## 📋 Product Management Scope & Goals

* **Asset Management:** Defining the CMDB class extensions required to track holographic handheld hardware.
* **Identity & Access:** Outlining REST integration points for secure device authentication and user profile syncing (e.g., OAuth 2.0 / Entra ID configurations).
* **Monitoring:** Implementing structured logging and monitoring standards to track device telemetry and integration health.

---

## 🤝 Contributors

* **[louise73boulware-crypto](https://github.com/louise73boulware-crypto)** - IT Product Management & ServiceNow System Administration
