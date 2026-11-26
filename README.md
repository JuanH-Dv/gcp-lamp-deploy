# Google Cloud: LAMP Stack Deployment

![GCP](https://img.shields.io/badge/Google%20Cloud-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)
![Compute Engine](https://img.shields.io/badge/Compute%20Engine-A8C7FA?style=for-the-badge&logo=googlecomputeengine&logoColor=black)


## Project Objective

This project demonstrates the rapid provisioning of a production-ready web server environment using **Google Cloud Marketplace**. The objective was to deploy a fully functional **LAMP stack** (Linux, Apache, MySQL, PHP) on a **Compute Engine** instance via the "Click to Deploy" solution. This exercise validates the ability to leverage cloud marketplaces for accelerated time-to-value, ensuring secure and standardized infrastructure setup without manual configuration overhead.


## Business Use Case

**Rapid Staging Environment for Web Development Teams**

In a corporate environment, development teams frequently require isolated, identical environments to test new features before merging to production. Manually installing and configuring a LAMP stack across multiple servers is time-consuming and prone to configuration drift.

*   **Problem**: Developers waste hours setting up local or cloud-based dev environments, leading to delays in the CI/CD pipeline.
*   **Solution**: By leveraging Cloud Marketplace solutions, DevOps teams can spin up standardized, pre-hardened web servers in under 5 minutes.
*   **Impact**: This approach reduces "environment setup" time by ~90%, allowing teams to focus on code development rather than infrastructure maintenance. It ensures that the staging environment mirrors the production configuration, minimizing "it works on my machine" bugs.


## Architecture

The solution utilizes a single Compute Engine instance pre-configured with the LAMP stack components. The architecture leverages Google Cloud's automated deployment pipelines to handle OS provisioning, package installation, and service configuration.


### Component Breakdown
| Component | Technology | Role |
| :--- | :--- | :--- |
| **Compute Engine** | `e2-medium` (us-central1-f) | Virtual Machine hosting the stack |
| **Web Server** | Apache 2.4 | Handles HTTP requests and serves content |
| **Database** | MySQL | Stores application data |
| **Runtime** | PHP | Server-side scripting engine |
| **OS** | Linux | Underlying operating system |

---

## Implementation Summary

*   **Infrastructure Provisioning**: Launched a new Google Cloud project and initialized resources within the `us-central1-f` zone using temporary lab credentials.
*   **Marketplace Integration**: Navigated Google Cloud Marketplace, identified the "LAMP Stack by Google Click to Deploy" solution, and executed the deployment workflow.
*   **API Enablement**: Dynamically enabled required APIs, including **Compute Engine API** and **Infrastructure Manager API**, to facilitate automated resource creation.
*   **Configuration Management**: Selected specific hardware constraints (`E2` series, `e2-medium` machine type) to optimize cost-performance ratio while adhering to project constraints.
*   **Service Verification**: Validated the successful startup of the Apache HTTP Server by accessing the generated public IP address and confirming the default deployment landing page.

<p align="center">
  <img src="https://github.com/JuanH-Dv/gcp-lamp-deploy/blob/main/screenshots/5da43368bdd5a1f3bd36f1689184910c.png?raw=true">
  <br>
  Resources created
</p>

## Validation

The deployment was validated through the following checks:
1.  **Console Status**: Verified the Compute Engine instance status changed from `Deploying` to `Running` with the message "lamp-1 has been deployed."
2.  **HTTP Connectivity**: Accessed the public `Site Url` provided by the instance details.
3.  **Application Response**: Confirmed the presence of the "Congratulations" page, indicating that:
    *   The Apache web server is responding to requests.
    *   PHP is correctly interpreting scripts.
    *   The LAMP stack integration is functional.

<p align="center">
  <img src="https://github.com/JuanH-Dv/gcp-lamp-deploy/blob/main/screenshots/b952a448ddb11c1cd98c10d6b339d4f4.png?raw=true">
  <br>
  Server default page working
</p>

## Outcomes

*   **Cloud Infrastructure**: Successfully deployed a scalable **LAMP stack** on **Google Cloud Platform (GCP)** using **Compute Engine** and **Cloud Marketplace**, reducing deployment time from hours to minutes.
*   **API Management**: Managed service dependencies by enabling and configuring critical APIs (**Compute Engine**, **Infrastructure Manager**) to support automated infrastructure provisioning.
*   **Cost Optimization**: Selected cost-effective **E2-series** machine types (`e2-medium`) to balance performance requirements with budget constraints for development environments.
*   **DevOps Workflow**: Executed full lifecycle management of cloud resources, including provisioning, verification, and secure teardown, ensuring compliance with resource governance policies.
*   **Troubleshooting**: Diagnosed and resolved connectivity issues by verifying DNS resolution, firewall rules, and service health checks post-deployment.

