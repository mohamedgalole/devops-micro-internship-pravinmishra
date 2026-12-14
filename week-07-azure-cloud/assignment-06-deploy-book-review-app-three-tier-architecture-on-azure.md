# Assignment 6 — Capstone: Deploy Book Review App (Three-Tier Architecture) on Azure

Part of the DevOps Micro Internship (DMI) Cohort 3 with Agentic AI

---

## Purpose

This is the most important assignment of the course. You will deploy the Book Review App in a production-ready, best-practice-compliant three-tier architecture on Azure: separated presentation, application, and database tiers, least-privilege network access, a controlled public entry point, protected secrets, and availability/monitoring evidence.

---

# Task 1 — Design the Azure Three-Tier Architecture

## Goal

Create an architecture diagram and implementation plan identifying the presentation, application, and database components, the chosen Azure services, the public entry point, and the internal traffic paths.

### Evidence

#### Screenshot 1 — Architecture diagram showing the public entry point, three tiers, network boundaries, and traffic flow

![Book Review Architecture Diagram](screenshots/Azure-Book-Review-Architecture.png)

---

# Book Review App – Architecture Assumptions and Selected Azure Services

## 1. Architecture Assumptions

- The Book Review application is a web-based application that users access through a browser.
- The application uses a three-tier architecture consisting of web, application and database layers.
- The web tier handles incoming HTTP/HTTPS requests.
- The application tier processes business logic and application requests.
- The database tier stores application data, including book reviews and user information.
- Each tier is separated using dedicated Azure virtual network subnets.
- Only the public entry point should be accessible from the internet.
- Communication between internal tiers should be restricted to required ports.

## 2. Selected Azure Services

| Azure Service | Purpose |
|---|---|
| Azure Virtual Network (VNet) | Provides private network connectivity. |
| Azure Subnets | Separates the web, application and database tiers. |
| Azure Virtual Machines | Hosts the application components on Ubuntu Linux. |
| Network Security Groups (NSGs) | Controls network traffic between tiers. |
| Azure Public Load Balancer | Provides a public entry point for incoming traffic. |
| NGINX | Acts as a reverse proxy for web traffic. |
| Node.js and Next.js | Runs the Book Review application. |
| PM2 | Manages and maintains the application process. |
| Azure Key Vault | Intended for secure storage of application secrets. |
| Azure Monitor | Intended for monitoring infrastructure and application health. |

## 3. Security and Availability Assumptions

- HTTPS should be used to secure public application traffic.
- Database resources should not be directly exposed to the internet.
- NSGs restrict unnecessary network access.
- Application secrets should be stored securely and never committed to GitHub.
- Monitoring and backups should support troubleshooting and recovery.
- PM2 helps maintain application process availability.

## 4. Deployment Environment

- Cloud Provider: Microsoft Azure
- Operating System: Ubuntu Linux
- Frontend: Next.js
- Application Runtime: Node.js
- Web Server / Reverse Proxy: NGINX
- Process Manager: PM2
- Architecture: Three-Tier Architecture

---

# Task 2 — Create the Azure Network Foundation

## Goal

Create a dedicated Resource Group and VNet with separate subnets for the web, application, and database tiers, keeping the application and database tiers without direct public access.

### Evidence

#### Screenshot 3 — Resource Group overview showing the assignment resources

![Azure Book Review Resource Group](screenshots/azure-book-review-resource-group-overview.png)

---

#### Screenshot 4 — VNet overview showing the address space and all required subnets

![Azure Vnet Overview](screenshots/azure-book-review-subnets-list.png)

---

#### Screenshot 5 — Route-table or Private DNS evidence where applicable

![Azure Route Table](screenshots/azure-book-review-route-table.png)

---

# Task 3 — Configure Security and Secret Management

## Goal

Apply least-privilege NSG rules so traffic flows Internet → public entry point → web tier → application tier → database tier, and store credentials in Azure Key Vault or another approved secure mechanism.

### Evidence

#### Screenshot 6 — NSG rules proving least-privilege access between the tiers

### Web NSG Rules
![Web VM NSG Rules](screenshots/azure-book-review-web-nsg.png)

### App NSG Rules
![App NSG Rules](screenshots/azure-book-review-app-nsg.png)

### DB NSG Rules
![DB NSG Rules](screenshots/azure-book-review-db-nsg.png)
---

#### Screenshot 7 — Key Vault or approved secret-management configuration (without displaying secret values)

Add your screenshot here.

---

# Task 4 — Deploy the Presentation (Web) Tier

## Goal

Deploy the Book Review App presentation layer on the approved web-tier compute service, configured to route requests to the internal application-tier endpoint, and not directly exposed except through the public entry service.

### Evidence

#### Screenshot 8 — Web-tier compute overview showing subnet and availability configuration

![Web Tier VM Overview](screenshots/azure-book-review-compute-overview.png)

---

#### Screenshot 9 — Terminal or service output proving the presentation layer is running

![Book Review Presentation](screenshots/azure-book-review-presentation.png)

---

# Task 5 — Deploy the Business (Application) Tier

## Goal

Deploy the Book Review App backend privately in the application subnet, configured to use the private database endpoint and secured environment values, reachable only through its internal endpoint.

### Evidence

#### Screenshot 10 — Application-tier compute overview showing private subnet placement

![App Tier VM Overview](screenshots/azure-book-review-app-vm-overview.png)

---

#### Screenshot 11 — Backend process, service, or listening-port evidence

![Azure Backend Process](screenshots/azure-book-review-backend-process.png)

![Azure Backend Process](screenshots/azure-book-review-backend-process-2.png)

---

#### Screenshot 12 — Internal health-check or API response (without exposing secrets)

Add your screenshot here.

---

# Task 6 — Deploy the ManScaged Database Tier

## Goal

Create a private Azure managed database (public access disabled), with availability/backup/retention settings, the Book Review App schema imported, and access restricted to the application tier only.

### Evidence

#### Sreenshot 13 — Database overview showing private connectivity and public access disabled

![Azure Private Connectivity](screenshots/azure-book-review-database-private-connectivity.png)

---

#### Screenshot 14 — Availability, backup, and retention configuration

![Azure Availability Backup and Retention](screenshots/azure-book-review-availability-backup-and-retention.png)

---

#### Screenshot 15 — Successful schema or connectivity verification (without exposing credentials)

![Schema]

---

# Task 7 — Configure Traffic Management, Availability, and Monitoring

## Goal

Configure the approved public entry service with health probes and backend pools, internal routing for the application tier where required, and enable Azure Monitor/diagnostics/logs/alerts for the key resources.

### Evidence

#### Screenshot 16 — Public entry service showing listener, frontend endpoint, and healthy web targets

![Azure Public frontend endpoint](screenshots/azure-book-review-frontend-endpoint.png)

---

#### Screenshot 17 — Internal application-tier load-balancing or routing configuration where applicable

![Internal App-tier LB](screenshots/azure-book-review-internal-app-tier-lb.png)

---

#### Screenshot 18 — Azure Monitor, diagnostic settings, logs, metrics, or alert evidence

![Azure Metrics and Alerts](screenshots/azure-book-review-metrics-and-alerts.png)

---

# Task 8 — Validate the Production-Style Deployment

## Goal

Confirm the Book Review App works end to end through the public endpoint, with at least one database read and one write, confirm private tiers are not internet-reachable, and complete a safe availability test.

### Evidence

#### Screenshot 19 — Browser showing the Book Review App through the public endpoint

![Book Review App On Browser](screenshots/azure-book-review-app-on-browser-public-endpoint.png)

---

#### Screenshot 20 — Proof of successful database-backed read and write operations

Add your screenshot here.

---

#### Screenshot 21 — Evidence that private tiers are not publicly accessible

![Private Tier](screenshots/azure-book-review-private-tier.png)

---

#### Screenshot 22 — Availability-test and healthy-target evidence

![Book Review Availability Test](screenshots/azure-book-review-availability-test.png)

---

#### Public Endpoint

Paste your public endpoint URL here:

`http://102.133.229.54:3000/`

---

### Notes

Summarize what worked, issues encountered and how they were fixed, and the availability/security/secrets/monitoring/backup choices made.

### Project Summary – Book Review App (Azure Three-Tier Architecture)

**1. What Worked**
- Successfully deployed the Book Review application environment on Microsoft Azure.
- Configured the Ubuntu virtual machine and installed the required application dependencies.
- Successfully built the Next.js frontend using `npm run build`.
- Configured the application to run on port 3000.
- Used PM2 to manage the application process and support automatic restarts.
- Configured NGINX as a reverse proxy to handle incoming web traffic.

**2. Issues Encountered and How They Were Fixed**
- **Frontend build issues:** Resolved configuration and build issues until the Next.js production build completed successfully.
- **Application accessibility:** The application was running on port 3000, but the browser could not access it. Checked the listening port using `sudo ss -tlnp` and investigated Azure Network Security Group inbound rules.
- **Port connectivity:** Created an inbound security rule for port 3000 during troubleshooting and checked the application server status.
- **Deployment configuration:** Verified that the frontend compiled successfully and generated the production build.

**3. Availability Choices**
- Used Azure Load Balancer to provide a public entry point for application traffic.
- Planned to use health probes to check application availability.
- Used PM2 to keep the application running and automatically restart it if it crashes.
- Designed the architecture with separate web, application and database tiers to improve reliability and maintainability.

**4. Security Choices**
- Used Azure Virtual Network with separate subnets for the web, application and database tiers.
- Applied Network Security Groups to control inbound and outbound traffic.
- Followed the principle of least privilege by restricting access between tiers.
- Designed the application and database tiers to use private networking rather than direct public exposure.
- Intended public application access to go through the Azure Public Load Balancer and NGINX.

**5. Secrets Management**
- Used environment configuration files to provide application settings.
- Avoided hardcoding sensitive configuration values directly into application source code.
- Sensitive credentials should remain private and should not be committed to GitHub.
- Azure Key Vault was identified as an option for securely storing production secrets.

**6. Monitoring and Logging**
- Used Linux commands to check application processes and listening ports.
- Used PM2 to monitor the application process and manage restarts.
- Azure Monitor and Log Analytics were identified for centralized monitoring, logging and troubleshooting.

**7. Backup and Recovery**
- Recognized the importance of protecting application and database data.
- Database backups and recovery procedures were considered important for disaster recovery.
- Backup automation and recovery testing were not yet verified as configured.

**Conclusion**

The project provided practical experience in deploying a full-stack application on Microsoft Azure using a three-tier architecture. I successfully built the Next.js application, configured the Ubuntu environment and worked through deployment and network connectivity challenges. The project also strengthened my understanding of Azure networking, load balancing, application security, secrets management, monitoring and backup strategies.

---

# Submission Instructions

- Add all required screenshots and links in your submission
- Do not expose passwords, keys, connection strings, or subscription IDs

---

# Completion Checklist

- [ ] Task 1: Architecture diagram and assumptions documented (Screenshots 1–2)
- [ ] Task 2: Network foundation created with isolated tiers (Screenshots 3–5)
- [ ] Task 3: Least-privilege security and secret management configured (Screenshots 6–7)
- [ ] Task 4: Presentation tier deployed (Screenshots 8–9)
- [ ] Task 5: Application tier deployed privately (Screenshots 10–12)
- [ ] Task 6: Managed database tier deployed privately (Screenshots 13–15)
- [ ] Task 7: Public entry, internal routing, and monitoring configured (Screenshots 16–18)
- [ ] Task 8: End-to-end validation and availability test completed (Screenshots 19–22, Public Endpoint, Notes)
- [ ] No sensitive data exposed

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) Cohort 3 — Agentic AI Track.*
