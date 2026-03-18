# BTW Blog Deployment to Self-Hosted VM via GitHub Actions Design Document

## 1. GitHub Repository Setup

**Action**: Initialize a new Git repository in the `btw-blog` directory, commit the existing `btw` source code, and create a new remote repository on GitHub under the user's account.
**Purpose**: To host the blog's source code, track changes, and serve as the trigger for GitHub Actions.

## 2. Containerization (Docker)

**Existing**: The `btw` project already includes `docker-compose.dev.yml` for local development, orchestrating `writer`, `publisher`, `tasks`, and a PostgreSQL database.
**Adaptation**: We will adapt the existing Docker setup for production deployment. This involves:
*   Verifying or creating `Dockerfile`s for the `writer`, `publisher`, and `tasks` services.
*   Creating a `docker-compose.prod.yml` file to define production services with correct networking and environment variable handling.
*   Configuring environment variables: `ADMIN_EMAIL`, `ADMIN_SLUG`, `SECRET`, `TASKS_DATABASE_URL`, and potentially SMTP and S3 credentials. These will be managed as GitHub Secrets.
**Purpose**: To package the application and its dependencies into isolated containers, ensuring consistent execution across different environments and simplifying deployment.

## 3. GitHub Actions Workflow

**Workflow Trigger**: The GitHub Actions workflow will be triggered on pushes to the `main` branch.
**Steps**:
1.  **Checkout Code**: Fetch the latest code.
2.  **Login to GitHub Container Registry (GHCR)**: Authenticate with GHCR.
3.  **Build Docker Images**: Build images for `writer`, `publisher`, `tasks` using `docker-compose.prod.yml`, then tag and push to GHCR.
4.  **SSH to VM**: Establish an SSH connection to the self-hosted VM using GitHub Secrets.
5.  **Pull and Deploy**: On the VM, pull latest Docker images from GHCR and deploy using `docker-compose -f docker-compose.prod.yml up -d`.
6.  **Database Migration (Optional but Recommended)**: Include a step to run database migrations on the VM after deployment.
**Purpose**: To automate the process of building, publishing, and deploying the Dockerized blog application to the self-hosted VM efficiently and reliably.

## 4. Self-Hosted VM Setup (Conceptual)

**Prerequisites**: The user will provision a Linux-based Virtual Machine (VM) from their preferred cloud provider.
**Essential Software**: Install Docker Engine and Docker Compose on the VM.
**Security Configuration**:
*   **SSH Key**: Configure an SSH key on the VM for secure access from GitHub Actions (public key in `~/.ssh/authorized_keys`, private key as a GitHub Secret).
*   **Firewall Rules**: Configure the VM's firewall to allow incoming SSH (port 22), HTTP (port 80), and HTTPS (port 443) traffic.
**Environment Variables**: The VM will need access to environment variables defined in `docker-compose.prod.yml`, passed securely via GitHub Actions.
**Purpose**: To provide a secure and functional environment for hosting the Dockerized `btw` blog, allowing GitHub Actions to deploy updates.
