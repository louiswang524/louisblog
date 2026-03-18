# BTW Blog Deployment Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** To deploy the BTW personal blog to a self-hosted VM using GitHub Actions, leveraging Docker for containerization and GitHub Container Registry for image storage.

**Architecture:** The solution involves a GitHub repository for the BTW blog source code, GitHub Actions for CI/CD automation, Docker for packaging the application services (writer, publisher, tasks, and PostgreSQL), and a self-hosted Linux VM to run the Dockerized application.

**Tech Stack:** Git, GitHub, GitHub Actions, Docker, Docker Compose, Linux (self-hosted VM), PostgreSQL.

---

### Task 1: Initialize Git Repository and Push to GitHub

**Goal**: Set up a new GitHub repository for the `btw-blog` project and push the initial codebase.

**Files:**
- Modify: `btw-blog/.git/config` (to add remote origin)

**Step 1: Create a new GitHub repository**

*   **Action**: User manually creates a new empty public GitHub repository (e.g., `my-personal-blog`) through the GitHub UI. The user provides the URL to the model.

**Step 2: Add remote origin and push initial commit**

*   **Action**: Add the newly created GitHub repository as the remote origin for the local `btw-blog` Git repository and push the `main` branch.
*   **Command**:
    ```bash
    cd btw-blog
    git remote add origin <NEW_GITHUB_REPO_URL>
    git branch -M main
    git push -u origin main
    ```
*   **Expected Output**: Successful push to the new GitHub repository.

---

### Task 2: Adapt Docker for Production

**Goal**: Create a `docker-compose.prod.yml` and verify `Dockerfile`s for the `btw` services to prepare for production deployment.

**Files:**
- Create: `btw-blog/docker-compose.prod.yml`
- Verify/Modify: `btw-blog/writer/Dockerfile`, `btw-blog/publisher/Dockerfile`, `btw-blog/tasks/Dockerfile` (if they exist)

**Step 1: Inspect existing Docker setup and identify Dockerfiles**

*   **Action**: Read `btw-blog/deploy/docker-compose.dev.yml` to understand the service definitions and build contexts. Check if explicit `Dockerfile`s exist in `writer`, `publisher`, and `tasks` directories.
*   **Command**:
    ```bash
    read btw-blog/deploy/docker-compose.dev.yml
    ls -F btw-blog/writer/
    ls -F btw-blog/publisher/
    ls -F btw-blog/tasks/
    ```
*   **Expected Output**: Contents of `docker-compose.dev.yml` and file listings of service directories.

**Step 2: Create `docker-compose.prod.yml`**

*   **Action**: Create a `docker-compose.prod.yml` file in the `btw-blog` directory. This file will define the `writer`, `publisher`, `tasks`, and `db` services for production. It will use environment variables for sensitive information.
*   **Code**:
    ```yaml
    # btw-blog/docker-compose.prod.yml
    version: '3.8'

    services:
      db:
        image: postgres:14-alpine
        restart: always
        environment:
          POSTGRES_DB: ${POSTGRES_DB}
          POSTGRES_USER: ${POSTGRES_USER}
          POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
        volumes:
          - db-data:/var/lib/postgresql/data
        networks:
          - btw-network

      writer:
        build: ./writer
        restart: always
        environment:
          TASKS_DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
          ADMIN_EMAIL: ${ADMIN_EMAIL}
          ADMIN_SLUG: ${ADMIN_SLUG}
          SECRET: ${SECRET}
          ADMIN_OTP: ${ADMIN_OTP} # Optional
          SMTP_HOST: ${SMTP_HOST} # Optional
          SMTP_PORT: ${SMTP_PORT} # Optional
          SMTP_USER: ${SMTP_USER} # Optional
          SMTP_PASS: ${SMTP_PASS} # Optional
          SMTP_FROM: ${SMTP_FROM} # Optional
          S3_ENDPOINT: ${S3_ENDPOINT} # Optional
          REACT_APP_S3_ENDPOINT: ${REACT_APP_S3_ENDPOINT} # Optional
          S3_BUCKET: ${S3_BUCKET} # Optional
          S3_KEY: ${S3_KEY} # Optional
          S3_SECRET: ${S3_SECRET} # Optional
        ports:
          - "9000:9000"
        depends_on:
          - db
        networks:
          - btw-network

      publisher:
        build: ./publisher
        restart: always
        environment:
          TASKS_DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
          ADMIN_SLUG: ${ADMIN_SLUG}
          SECRET: ${SECRET}
        ports:
          - "9222:9222"
        depends_on:
          - db
        networks:
          - btw-network

      tasks:
        build: ./tasks
        restart: always
        environment:
          TASKS_DATABASE_URL: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
          SECRET: ${SECRET}
        depends_on:
          - db
        networks:
          - btw-network

    volumes:
      db-data:

    networks:
      btw-network:
        driver: bridge
    ```
*   **Expected Output**: `docker-compose.prod.yml` created.

**Step 3: Commit `docker-compose.prod.yml`**

*   **Action**: Commit the new `docker-compose.prod.yml` file.
*   **Command**:
    ```bash
    cd btw-blog
    git add docker-compose.prod.yml
    git commit -m "feat: Add production Docker Compose configuration"
    ```
*   **Expected Output**: Successful commit.

---

### Task 3: Set up GitHub Secrets

**Goal**: Guide the user to set up necessary environment variables as GitHub Secrets for secure deployment.

**Action**: Instruct the user to manually create the following GitHub Secrets in their repository settings:
*   `ADMIN_EMAIL`
*   `ADMIN_SLUG`
*   `SECRET` (generate a strong, unique secret)
*   `POSTGRES_DB`
*   `POSTGRES_USER`
*   `POSTGRES_PASSWORD`
*   `VM_HOST` (IP address or hostname of the self-hosted VM)
*   `VM_USERNAME` (SSH username for the VM)
*   `VM_SSH_KEY` (Private SSH key for connecting to the VM)
*   (Optional) `ADMIN_OTP`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `SMTP_FROM`, `S3_ENDPOINT`, `REACT_APP_S3_ENDPOINT`, `S3_BUCKET`, `S3_KEY`, `S3_SECRET`

**Purpose**: To securely pass sensitive information to the GitHub Actions workflow without exposing it in the repository.

---

### Task 4: Create GitHub Actions Workflow

**Goal**: Create a GitHub Actions workflow to build, push, and deploy the Dockerized blog.

**Files:**
- Create: `btw-blog/.github/workflows/deploy.yml`

**Step 1: Create GitHub Actions directory**

*   **Action**: Create the `.github/workflows` directory.
*   **Command**:
    ```bash
    cd btw-blog
    mkdir -p .github/workflows
    ```
*   **Expected Output**: Directory created.

**Step 2: Create `deploy.yml` workflow file**

*   **Action**: Create the `deploy.yml` file within `.github/workflows`. This workflow will build Docker images, push them to GitHub Container Registry, and deploy to the VM.
*   **Code**:
    ```yaml
    # btw-blog/.github/workflows/deploy.yml
    name: Deploy BTW Blog to VM

    on:
      push:
        branches:
          - main

    jobs:
      deploy:
        runs-on: ubuntu-latest

        steps:
          - name: Checkout code
            uses: actions/checkout@v3

          - name: Login to GitHub Container Registry
            uses: docker/login-action@v2
            with:
              registry: ghcr.io
              username: ${{ github.actor }}
              password: ${{ secrets.GITHUB_TOKEN }}

          - name: Set up Docker Buildx
            uses: docker/setup-buildx-action@v2

          - name: Build and push writer image
            uses: docker/build-push-action@v4
            with:
              context: ./writer
              push: true
              tags: ghcr.io/${{ github.repository_owner }}/${{ github.event.repository.name }}/writer:latest
              file: ./writer/Dockerfile

          - name: Build and push publisher image
            uses: docker/build-push-action@v4
            with:
              context: ./publisher
              push: true
              tags: ghcr.io/${{ github.repository_owner }}/${{ github.event.repository.name }}/publisher:latest
              file: ./publisher/Dockerfile

          - name: Build and push tasks image
            uses: docker/build-push-action@v4
            with:
              context: ./tasks
              push: true
              tags: ghcr.io/${{ github.repository_owner }}/${{ github.event.repository.name }}/tasks:latest
              file: ./tasks/Dockerfile

          - name: Deploy to VM via SSH
            uses: appleboy/ssh-action@master
            with:
              host: ${{ secrets.VM_HOST }}
              username: ${{ secrets.VM_USERNAME }}
              key: ${{ secrets.VM_SSH_KEY }}
              script: |
                cd /path/to/your/blog # IMPORTANT: Replace with the actual path on your VM where you want to deploy
                echo "${{ secrets.VM_SSH_KEY }}" > ~/.ssh/id_rsa
                chmod 600 ~/.ssh/id_rsa
                docker login ghcr.io -u ${{ github.actor }} -p ${{ secrets.GITHUB_TOKEN }}
                docker-compose -f docker-compose.prod.yml pull
                docker-compose -f docker-compose.prod.yml up -d
                # Optional: Run database migrations if btw has them
                # docker-compose -f docker-compose.prod.yml exec db bash -c "psql -U ${POSTGRES_USER} -d ${POSTGRES_DB} -f /path/to/migrations.sql" # Example migration
    ```
*   **Expected Output**: `deploy.yml` created.

**Step 3: Commit GitHub Actions workflow**

*   **Action**: Commit the new GitHub Actions workflow file.
*   **Command**:
    ```bash
    cd btw-blog
    git add .github/workflows/deploy.yml
    git commit -m "ci: Add GitHub Actions workflow for VM deployment"
    ```
*   **Expected Output**: Successful commit.

---

### Task 5: Self-Hosted VM Setup

**Goal**: Provide instructions for the user to set up their self-hosted VM.

**Action**: Instruct the user to perform the following steps on their chosen Linux VM:

1.  **Provision VM**: Create a new Linux VM (e.g., Ubuntu, Debian).
2.  **Install Docker**: Install Docker Engine and Docker Compose.
    *   Example for Ubuntu:
        ```bash
        sudo apt update
        sudo apt install apt-transport-https ca-certificates curl software-properties-common
        curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
        echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
        sudo apt update
        sudo apt install docker-ce docker-ce-cli containerd.io
        sudo usermod -aG docker $USER # Add your user to the docker group
        # Logout and log back in for group changes to take effect
        sudo apt install docker-compose-plugin # For newer Docker versions
        # Or for older versions:
        # sudo curl -L "https://github.com/docker/compose/releases/download/v2.2.3/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
        # sudo chmod +x /usr/local/bin/docker-compose
        ```
3.  **Configure SSH Access**:
    *   Generate an SSH key pair on your local machine if you don't have one: `ssh-keygen -t rsa -b 4096 -C "your_email@example.com"`
    *   Copy the public key (`~/.ssh/id_rsa.pub`) to the VM's `~/.ssh/authorized_keys` file.
        ```bash
        ssh-copy-id -i ~/.ssh/id_rsa.pub <VM_USERNAME>@<VM_HOST>
        # Or manually:
        # ssh <VM_USERNAME>@<VM_HOST> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && touch ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
        # cat ~/.ssh/id_rsa.pub | ssh <VM_USERNAME>@<VM_HOST> "cat >> ~/.ssh/authorized_keys"
        ```
    *   The *private* key (`~/.ssh/id_rsa`) will be used for the `VM_SSH_KEY` GitHub Secret.
4.  **Create Deployment Directory**: Create a directory on the VM where the `btw-blog` repository will reside.
    ```bash
    ssh <VM_USERNAME>@<VM_HOST> "mkdir -p /path/to/your/blog" # e.g., /opt/btw-blog
    ```
5.  **Firewall Configuration**: Open necessary ports.
    *   Example for `ufw` (Ubuntu):
        ```bash
        sudo ufw allow ssh
        sudo ufw allow http
        sudo ufw allow https
        sudo ufw enable
        ```
6.  **Install Git**: Install Git on the VM if it's not already installed.
    ```bash
    sudo apt install git
    ```

**Purpose**: To prepare the VM to receive and run the Dockerized BTW blog application.
