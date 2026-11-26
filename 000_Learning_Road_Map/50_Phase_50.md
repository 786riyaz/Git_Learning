# Phase 50: GitLab Self-Managed – Complete Learning Guide

In Phase 49, we learned GitLab Security, including protected branches, protected tags, security scanning, vulnerability management, secure CI/CD variables, Runner security, and access control.

Now we will learn **GitLab Self-Managed**.

Until now, we have primarily discussed using GitLab as a hosted platform. But what if an organization wants to run its own GitLab server?

For example, suppose you are working in a software company that wants to:

- Host Git repositories on its own infrastructure.
- Control where its source code is stored.
- Manage its own GitLab users.
- Configure its own CI/CD infrastructure.
- Control server security and backups.
- Integrate GitLab with internal applications.
- Manage its own GitLab environment.

This is where GitLab Self-Managed becomes useful.

---

# Topics Covered

1. Understanding GitLab Self-Managed.
2. GitLab.com vs GitLab Self-Managed.
3. GitLab architecture.
4. GitLab server requirements.
5. GitLab installation options.
6. Installing GitLab on Ubuntu.
7. Understanding GitLab Omnibus.
8. GitLab configuration.
9. GitLab URL configuration.
10. GitLab Nginx configuration.
11. GitLab PostgreSQL.
12. GitLab Redis.
13. GitLab background jobs.
14. GitLab Runner installation.
15. GitLab backup.
16. GitLab restore.
17. GitLab upgrades.
18. GitLab SSL configuration.
19. GitLab SMTP configuration.
20. GitLab monitoring.
21. GitLab logs.
22. GitLab troubleshooting.
23. GitLab administration.
24. Self-managed GitLab security.
25. Practical GitLab server deployment.
26. Interview questions.

---

# 1. Understanding GitLab Self-Managed

GitLab Self-Managed means installing and operating GitLab on infrastructure that your organization controls.

Instead of using GitLab's hosted infrastructure, you deploy GitLab on your own server or cloud infrastructure.

### Simple Definition

GitLab Self-Managed is a deployment model in which an organization installs, configures, maintains, and operates its own GitLab instance.

### Example

Suppose you have a software company with 50 developers.

Your company wants to store its source code privately.

You can install GitLab on:

- AWS EC2.
- Azure Virtual Machines.
- Google Cloud Compute Engine.
- A physical server.
- A private data center.
- A supported virtual machine environment.

After installation, your developers can access GitLab through a URL such as:

```text
https://gitlab.company.com
```

They can use it to:

- Create projects.
- Push code.
- Create branches.
- Create Merge Requests.
- Manage issues.
- Configure CI/CD pipelines.
- Manage users and permissions.

### GitLab Self-Managed Architecture

```text
                 Developers
                      |
                      |
                      v
             gitlab.company.com
                      |
                      v
                GitLab Server
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      Git Repos    Database     CI/CD
          |           |           |
          v           v           v
      Git Data    PostgreSQL   GitLab Runner
                                  |
                                  v
                             Build / Test
                                  |
                                  v
                               Deploy
```

### Important

GitLab Self-Managed is not simply installing Git.

It involves operating an entire application platform, including its database, storage, web services, background processing, security, upgrades, and backups.

---

# 2. GitLab.com vs GitLab Self-Managed

GitLab provides two major deployment models.

1. GitLab.com
2. GitLab Self-Managed

Let's understand the difference.

| Feature | GitLab.com | GitLab Self-Managed |
|---|---|---|
| Hosting | Managed by GitLab | Managed by your organization |
| Installation | Not required | Required |
| Server Management | GitLab manages infrastructure | Organization manages infrastructure |
| Maintenance | Mostly handled by GitLab | Your responsibility |
| Backups | Managed service capabilities | You configure and maintain backups |
| Infrastructure Control | Limited | Greater control |
| Customization | Within hosted platform capabilities | More infrastructure-level control |
| Updates | Managed by GitLab | Organization schedules upgrades |
| Networking | Hosted service networking | Can integrate with private infrastructure |
| Responsibility | Shared with GitLab | Greater operational responsibility |

### Example: GitLab.com

You visit:

```text
https://gitlab.com
```

Create an account and start using GitLab.

You do not install or manage its application server.

### Example: GitLab Self-Managed

Your company deploys GitLab on an AWS EC2 instance.

You access:

```text
https://gitlab.company.com
```

Your organization manages:

- Server.
- Storage.
- Database.
- Updates.
- Backups.
- Monitoring.
- Security.
- Availability.

### When Should You Use GitLab Self-Managed?

Self-managed GitLab can be appropriate when:

- You need infrastructure-level control.
- Your organization has specific network requirements.
- You need to integrate with internal systems.
- You have operational requirements that favor self-hosting.
- You want to manage your own infrastructure and data location.

However, self-hosting also introduces maintenance and security responsibilities.

---

# 3. Understanding GitLab Architecture

Before installing GitLab, you should understand its architecture.

GitLab is a large application made up of multiple services.

The exact architecture depends on the deployment type and version.

### Important Components

| Component | Responsibility |
|---|---|
| Nginx | Handles HTTP/HTTPS requests |
| GitLab Rails | Main application and business logic |
| PostgreSQL | Stores relational application data |
| Redis | Supports caching, coordination, and background processing |
| Sidekiq | Executes background jobs |
| Gitaly | Provides Git repository storage and operations |
| Workhorse | Handles certain HTTP requests and Git-related traffic efficiently |
| GitLab Shell | Supports Git SSH access |
| GitLab Runner | Executes CI/CD jobs |

Let's understand each one.

## 3.1 Nginx

Nginx is a web server and reverse proxy.

It receives incoming HTTP/HTTPS requests and routes them to the appropriate application services.

Example:

```text
Browser
   |
   v
Nginx
   |
   v
GitLab Application
```

For example:

```text
https://gitlab.company.com
```

The browser communicates with the GitLab server through its web interface.

## 3.2 GitLab Rails

GitLab's main application is built primarily using Ruby on Rails.

It handles application functionality such as:

- User authentication.
- Projects.
- Groups.
- Issues.
- Merge Requests.
- Repository management interfaces.
- Application APIs.

When you create a GitLab project, the Rails application processes that request.

## 3.3 PostgreSQL

PostgreSQL is the relational database used by GitLab.

It stores structured application information such as:

- Users.
- Projects.
- Groups.
- Issues.
- Merge Request information.
- Permissions.
- Application settings.

Example:

```text
GitLab Application
        |
        v
    PostgreSQL
        |
        v
 Application Data
```

**Important:** Git repository contents are not stored as ordinary project records inside PostgreSQL. Git repository storage is handled separately.

## 3.4 Redis

Redis is an in-memory data store used by GitLab for several purposes, including caching and coordination.

It also supports background job processing infrastructure.

Example:

```text
GitLab Application
        |
        v
       Redis
        |
        v
  Background Job Queue
```

## 3.5 Sidekiq

Sidekiq processes background jobs.

Some tasks should not block a user's HTTP request.

Examples:

- Sending emails.
- Processing certain events.
- Performing asynchronous operations.
- Executing scheduled background tasks.

Instead of making the user wait for all processing, GitLab can enqueue work for background execution.

## 3.6 Gitaly

Gitaly provides Git repository storage and Git operations.

For example:

When you push code:

```bash
git push origin main
```

GitLab needs to receive and process Git data.

Gitaly handles Git repository operations.

A simplified architecture:

```text
Developer
    |
    v
GitLab Server
    |
    v
Gitaly
    |
    v
Git Repository Storage
```

## 3.7 GitLab Workhorse

GitLab Workhorse is a reverse proxy component that handles certain requests efficiently.

It helps manage operations such as:

- Git HTTP requests.
- Large file uploads.
- Certain file transfers.
- Requests that benefit from specialized handling.

## 3.8 GitLab Shell

GitLab Shell supports GitLab's SSH-based Git operations.

For example:

```bash
git clone git@gitlab.company.com:team/project.git
```

GitLab Shell helps handle the SSH-side Git request and integrates with GitLab's authorization mechanisms.

## 3.9 GitLab Runner

GitLab Runner executes CI/CD jobs.

Suppose you configure:

```yaml
test:
  script:
    - npm ci
    - npm test
```

GitLab schedules the job, and an eligible Runner executes it.

### Complete Architecture

```text
                  Developer
                      |
                      v
                GitLab Server
                      |
              +-------+-------+
              |               |
              v               v
            Nginx         GitLab Shell
              |               |
              v               v
        GitLab Workhorse   SSH Git Access
              |
              v
         GitLab Rails
              |
       +------+------+------+
       |      |      |      |
       v      v      v      v
   PostgreSQL Redis Sidekiq Gitaly
                         |
                         v
                  Background Jobs

                  GitLab Runner
                       |
                       v
                 CI/CD Execution
```

This is a conceptual overview. Actual service topology can be distributed across multiple servers.

---

# 4. GitLab Server Requirements

Before installing GitLab, you need appropriate server resources.

Suppose you want to install GitLab on AWS EC2.

You should consider:

- CPU.
- RAM.
- Storage.
- Operating system.
- Network.
- Number of users.
- Repository size.
- CI/CD workload.

### Example Server Specification

For a small learning or testing environment, you might begin with:

| Resource | Example |
|---|---|
| Operating System | Supported Ubuntu Server LTS |
| CPU | 2–4 vCPUs |
| RAM | 8 GB or more as a practical starting point |
| Storage | 50–100 GB SSD |
| Network | Public or private access, as required |
| Domain | Optional for initial testing |
| SSL | Recommended for production |

These are illustrative starting points, not official minimum or production-sizing guarantees.

Actual requirements depend on GitLab version, workload, concurrent users, repository size, and enabled features.

### Why Is RAM Important?

GitLab runs multiple services.

For example:

```text
GitLab Rails
PostgreSQL
Redis
Sidekiq
Gitaly
Nginx
```

All these components consume system resources.

If the server has insufficient RAM, it may experience:

- Slow responses.
- Service failures.
- Out-of-memory errors.
- Poor CI/CD performance.

### Why Is Storage Important?

GitLab stores:

- Git repositories.
- Database data.
- Uploaded files.
- Job artifacts.
- Container images, if using its Container Registry.
- Logs.
- Backups.

Storage requirements can grow significantly over time.

### Important

Do not use a small production server specification just because it is sufficient for a short learning exercise.

Production sizing requires capacity planning.

---

# 5. Understanding GitLab Installation Options

GitLab supports different installation and deployment approaches.

The appropriate method depends on your infrastructure and operational requirements.

### Common Installation Options

| Installation Method | Description |
|---|---|
| Linux Package (Omnibus) | Integrated installation package |
| Docker | Run GitLab in containers |
| Kubernetes | Deploy GitLab using Kubernetes-supported deployment approaches |
| Source Installation | Install and configure GitLab from source code |

For most beginners learning self-managed GitLab, the Linux package installation is a practical starting point.

### 5.1 Linux Package Installation

GitLab provides an integrated Linux package commonly called the Omnibus package.

It bundles GitLab application components and manages their configuration and services.

### 5.2 Docker Installation

GitLab can also be deployed using Docker.

Example:

```bash
docker run
```

However, a proper GitLab Docker deployment requires persistent storage, configuration, networking, and resource planning.

It is not simply a matter of starting a container without considering data persistence.

### 5.3 Kubernetes Installation

Kubernetes-based deployments are useful for organizations operating containerized infrastructure.

They require additional Kubernetes operational knowledge.

### 5.4 Source Installation

Source installation involves manually managing more of the application's installation and dependencies.

It is generally not the easiest route for beginners.

**For this phase, we will focus primarily on the Linux package installation method.**

---

# 6. Installing GitLab on Ubuntu

Now let's understand how to install GitLab on an Ubuntu server.

We will use an example AWS EC2 server.

### Step 1: Create an Ubuntu Server

Create an EC2 instance with a supported Ubuntu version.

For example:

```text
Operating System:
Ubuntu Server 24.04 LTS

Instance:
Suitable general-purpose instance

Storage:
SSD-backed EBS volume
```

Verify that your chosen Ubuntu release is supported by the GitLab version you plan to install.

### Step 2: Connect to the Server

From your local terminal:

```bash
ssh -i my-key.pem ubuntu@YOUR_SERVER_IP
```

Example:

```bash
ssh -i my-key.pem ubuntu@203.0.113.10
```

Replace the example address with your actual server address.

### Step 3: Update Packages

Run:

```bash
sudo apt update
```

Then:

```bash
sudo apt upgrade -y
```

This updates installed system packages.

### Step 4: Install Required Packages

Install commonly required utilities:

```bash
sudo apt install -y curl openssh-server ca-certificates tzdata perl
```

If you want GitLab to send email, you may also install and configure a mail transfer agent, or use an external SMTP service.

### Step 5: Configure GitLab Package Repository

GitLab provides an official installation script for configuring its package repository.

For GitLab Community Edition, the general repository setup command is:

```bash
curl "https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.deb.sh" | sudo bash
```

For Enterprise Edition, the package repository is different.

**Security note:** Before executing a remote installation script with administrator privileges, inspect the script and verify that it comes from the official GitLab package distribution source.

### Step 6: Set the External URL

Choose the URL through which users will access GitLab.

For example:

```text
http://gitlab.company.com
```

For initial testing, you can use an accessible server IP address.

For production, use a proper domain and HTTPS.

### Step 7: Install GitLab

For Community Edition:

```bash
sudo EXTERNAL_URL="http://gitlab.company.com" apt install gitlab-ce
```

For Enterprise Edition, use the corresponding `gitlab-ee` package and repository.

The installation process configures and starts the bundled services.

### Step 8: Wait for Installation

GitLab may take several minutes to initialize.

You can check the services using:

```bash
sudo gitlab-ctl status
```

Expected output will show the status of various GitLab services.

For example:

```text
run: nginx: (pid ...)
run: postgresql: (pid ...)
run: redis: (pid ...)
run: puma: (pid ...)
run: sidekiq: (pid ...)
```

The exact service names depend on GitLab version and architecture.

### Step 9: Access GitLab

Open:

```text
http://gitlab.company.com
```

You should see the GitLab login page after successful installation.

### Step 10: Retrieve Initial Root Password

For a new Linux package installation, an initial root password may be generated and stored temporarily.

You can check:

```bash
sudo cat /etc/gitlab/initial_root_password
```

The file is generally removed automatically after its retention period.

Use the credentials to sign in and establish your administrator access.

**Important:** Change the initial password and configure appropriate authentication controls immediately.

---

# 7. Understanding GitLab Omnibus

GitLab Omnibus is the integrated Linux package distribution for GitLab.

It simplifies installation and management by packaging GitLab and many of its required components.

### Without an Integrated Package

You would need to manage multiple components separately:

```text
GitLab Application
PostgreSQL
Redis
Nginx
Sidekiq
Gitaly
GitLab Shell
Other Dependencies
```

### With GitLab Omnibus

The integrated package manages many of these components through a unified configuration system.

### Main Configuration File

The main configuration file is:

```text
/etc/gitlab/gitlab.rb
```

This file contains GitLab configuration settings.

Examples:

- External URL.
- Nginx configuration.
- SSL settings.
- SMTP configuration.
- Database configuration.
- Service settings.

### Important Commands

Check GitLab status:

```bash
sudo gitlab-ctl status
```

Restart GitLab services:

```bash
sudo gitlab-ctl restart
```

Stop services:

```bash
sudo gitlab-ctl stop
```

Start services:

```bash
sudo gitlab-ctl start
```

Reconfigure GitLab:

```bash
sudo gitlab-ctl reconfigure
```

View logs:

```bash
sudo gitlab-ctl tail
```

### What Does `gitlab-ctl reconfigure` Do?

It reads the configuration in:

```text
/etc/gitlab/gitlab.rb
```

Then applies the desired configuration to GitLab's managed services.

For example, if you change the external URL, you typically need to reconfigure GitLab.

### Important

Do not edit generated service configuration files directly when the setting should be managed through `/etc/gitlab/gitlab.rb`.

Otherwise, your changes may be overwritten during reconfiguration.

---

# 8. Understanding GitLab Configuration

GitLab configuration is primarily managed through:

```text
/etc/gitlab/gitlab.rb
```

Let's understand common settings.

### 8.1 External URL

Example:

```ruby
external_url 'https://gitlab.company.com'
```

This tells GitLab which URL users should use to access the application.

### 8.2 Time Zone

GitLab's time zone behavior should be configured according to the server and application requirements.

For example, Linux server time zone can be inspected with:

```bash
timedatectl
```

To configure the server time zone:

```bash
sudo timedatectl set-timezone Asia/Kolkata
```

This configures the operating system time zone. Application-specific time zone behavior may have separate settings.

### 8.3 Configuration Changes

After changing the configuration file:

```bash
sudo gitlab-ctl reconfigure
```

Then verify:

```bash
sudo gitlab-ctl status
```

### 8.4 Configuration Backup

Before major configuration changes, create a copy:

```bash
sudo cp /etc/gitlab/gitlab.rb /etc/gitlab/gitlab.rb.backup
```

Also protect sensitive configuration files.

---

# 9. Understanding GitLab URL Configuration

The external URL is the main address used to access GitLab.

Example:

```text
https://gitlab.company.com
```

You configure it in:

```text
/etc/gitlab/gitlab.rb
```

Example:

```ruby
external_url 'https://gitlab.company.com'
```

### Why Is External URL Important?

GitLab uses the external URL to determine the address used in generated links and application behavior.

For example:

- Login links.
- Repository clone URLs.
- Merge Request links.
- API links.
- Redirects.

### Domain Configuration

Suppose your EC2 server has a public IP:

```text
203.0.113.10
```

You create a DNS record:

```text
gitlab.company.com
```

Point it to your server's public IP.

Conceptually:

```text
gitlab.company.com
        |
        v
DNS Resolution
        |
        v
EC2 Public IP
        |
        v
GitLab Server
```

The example IP is documentation-only; use your actual address.

### DNS Records

For a typical setup, you need an appropriate DNS record such as:

```text
Type: A

Name: gitlab

Value: YOUR_SERVER_PUBLIC_IP
```

If your server uses a load balancer or reverse proxy, DNS should point to the appropriate frontend instead.

---

# 10. Understanding GitLab Nginx Configuration

Nginx is commonly used as the web server and reverse proxy in a GitLab Linux package installation.

### What Does Nginx Do?

It receives incoming HTTP/HTTPS traffic and routes it to the relevant GitLab services.

Example:

```text
Browser
   |
   v
Nginx
   |
   v
GitLab Workhorse
   |
   v
GitLab Rails
```

### Default Ports

| Port | Purpose |
|---|---|
| 80 | HTTP |
| 443 | HTTPS |
| 22 | SSH |

The actual SSH port may differ depending on your configuration.

### Configure Nginx Through GitLab

In the Linux package installation, Nginx settings are generally managed through:

```text
/etc/gitlab/gitlab.rb
```

For example:

```ruby
external_url 'https://gitlab.company.com'
```

GitLab's package can configure its bundled Nginx based on this URL.

### Check Nginx Status

```bash
sudo gitlab-ctl status nginx
```

### Restart Nginx

```bash
sudo gitlab-ctl restart nginx
```

### Important

If you place GitLab behind an external reverse proxy or load balancer, you must configure the proxy headers, TLS termination, and GitLab's trusted proxy settings correctly.

Do not assume that configuring the domain alone completes the reverse-proxy setup.

---

# 11. Understanding GitLab PostgreSQL

PostgreSQL is the relational database used by GitLab.

It stores structured application information.

### Example

Suppose you create a project:

```text
Expense Tracker
```

GitLab needs to store information about:

- Project name.
- Project namespace.
- Project permissions.
- Members.
- Issues.
- Merge Requests.
- Settings.

These are examples of application data stored through GitLab's database layer.

### PostgreSQL Architecture

```text
GitLab Rails
     |
     v
 PostgreSQL
     |
     v
Application Database
```

### Why Does GitLab Need PostgreSQL?

Because GitLab is a complex application with structured relationships.

For example:

```text
Users
  |
  v
Groups
  |
  v
Projects
  |
  v
Issues
  |
  v
Merge Requests
```

PostgreSQL stores and manages this relational application data.

### Check PostgreSQL Status

```bash
sudo gitlab-ctl status postgresql
```

### Important

For standard Linux package installations, GitLab generally manages its bundled PostgreSQL configuration.

Do not manually modify its internal database configuration without understanding GitLab's supported administration procedures.

Also, do not confuse PostgreSQL data with Git repository storage.

---

# 12. Understanding GitLab Redis

Redis is an in-memory data store used by GitLab for caching and coordination.

It supports several application services.

### Example

Suppose multiple users access GitLab simultaneously.

Redis can support operations involving:

- Caching.
- Coordination.
- Background job infrastructure.
- Temporary application data.

### Redis Architecture

```text
GitLab Application
        |
        v
       Redis
        |
        v
 Application Coordination
```

### Check Redis Status

```bash
sudo gitlab-ctl status redis
```

### Important

Redis is not the primary permanent database for GitLab's project and user records.

PostgreSQL stores the main structured application data.

---

# 13. Understanding GitLab Background Jobs

Some operations should not execute directly during an HTTP request.

For this reason, GitLab uses background processing.

One important component is Sidekiq.

### Example

Suppose a user performs an operation that triggers an email notification.

Instead of delaying the entire web request while the email is sent, GitLab can enqueue the task for background processing.

### Architecture

```text
User Request
     |
     v
GitLab Application
     |
     v
Background Job Queue
     |
     v
   Sidekiq
     |
     v
Execute Job
```

### Common Background Tasks

- Sending notifications.
- Processing asynchronous events.
- Scheduled operations.
- Various application maintenance tasks.

### Check Sidekiq Status

```bash
sudo gitlab-ctl status sidekiq
```

### Troubleshooting

If background jobs are not processing, inspect the relevant logs:

```bash
sudo gitlab-ctl tail sidekiq
```

Also check the health of Redis and PostgreSQL because background processing may depend on them.

---

# 14. Understanding GitLab Runner Installation

GitLab Runner is responsible for executing CI/CD jobs.

Remember:

**GitLab manages pipelines; GitLab Runner executes jobs.**

Suppose you have:

```yaml
stages:
  - test
  - build

test:
  stage: test
  script:
    - npm ci
    - npm test

build:
  stage: build
  script:
    - npm run build
```

GitLab schedules these jobs.

A compatible Runner executes them.

### Runner Architecture

```text
GitLab Server
     |
     v
Pipeline Scheduler
     |
     v
GitLab Runner
     |
     v
Execute CI/CD Jobs
```

### Installing GitLab Runner on Ubuntu

The following is a general installation approach for a compatible Ubuntu server.

First, configure the official GitLab Runner package repository.

GitLab provides an installation script:

```bash
curl -L "https://packages.gitlab.com/install/repositories/runner/gitlab-runner/script.deb.sh" | sudo bash
```

As with any remote installation script, verify its source before running it with elevated privileges.

Install:

```bash
sudo apt install gitlab-runner
```

Check version:

```bash
gitlab-runner --version
```

Check service status:

```bash
sudo gitlab-runner status
```

### Register a Runner

Runner registration connects the Runner to GitLab.

In the GitLab project or Group, locate the Runner registration instructions.

Use the supported authentication token provided by GitLab.

A modern registration command generally follows this structure:

```bash
sudo gitlab-runner register
```

The interactive registration process asks for details such as:

```text
GitLab instance URL
Runner authentication token
Runner description
Tags
Executor
```

### Understanding Executors

An executor determines how jobs run.

Common executor types:

| Executor | Description |
|---|---|
| Shell | Runs jobs directly in the Runner environment |
| Docker | Runs jobs in Docker containers |
| Kubernetes | Runs jobs using Kubernetes |
| SSH | Runs jobs on a remote machine |

### Example: Docker Executor

Suppose your Node.js application uses:

```yaml
image: node:22

test:
  script:
    - npm ci
    - npm test
```

A Docker executor can run the job using a Node.js container image.

### Important

A Runner is not automatically safe just because it uses Docker.

Container isolation, privileged mode, volume mounts, host access, and credentials must all be configured carefully.

---

# 15. Understanding GitLab Backup

Backup is one of the most important responsibilities of a self-managed GitLab administrator.

Suppose your GitLab server crashes.

Without backups, your organization may lose important information.

### What Should Be Backed Up?

Depending on your architecture and configuration:

- Git repositories.
- Database data.
- Uploaded files.
- CI/CD artifacts.
- LFS objects.
- Container Registry data.
- Other supported application data.

Some external services or storage locations require separate backup procedures.

### Why Is Backup Important?

Imagine your company stores five years of development history in GitLab.

A server failure could result in:

- Lost source code.
- Lost project information.
- Lost Merge Request data.
- Lost issues.
- Lost uploaded files.
- Business disruption.

### Create a GitLab Backup

For the Linux package installation:

```bash
sudo gitlab-backup create
```

This creates a backup using GitLab's backup mechanism.

### Find Backup Files

A typical backup directory is:

```text
/var/opt/gitlab/backups/
```

Inspect it:

```bash
sudo ls -lh /var/opt/gitlab/backups/
```

### Backup Configuration Files

GitLab's application backup does not replace backing up configuration and secrets.

For example, preserve:

```text
/etc/gitlab/gitlab.rb
/etc/gitlab/gitlab-secrets.json
```

These files are sensitive and must be stored securely.

### Backup Best Practices

1. Schedule regular backups.
2. Store backups outside the GitLab server.
3. Encrypt backups where appropriate.
4. Restrict backup access.
5. Monitor backup success and failure.
6. Test restoration regularly.
7. Keep configuration and secrets backups.
8. Define recovery objectives.

### Understanding RPO and RTO

**RPO – Recovery Point Objective**

The maximum acceptable amount of data loss measured in time.

Example:

```text
RPO = 24 hours
```

This means the organization accepts losing at most approximately 24 hours of data, according to its recovery plan.

**RTO – Recovery Time Objective**

The maximum acceptable time required to restore the service.

Example:

```text
RTO = 4 hours
```

This means the organization aims to restore GitLab within four hours.

These are business recovery targets, not automatic guarantees from the backup command.

---

# 16. Understanding GitLab Restore

Creating backups is not enough.

You must also know how to restore them.

### Example Scenario

Your GitLab server crashes.

You create a new server and want to restore the previous GitLab instance.

### General Restore Process

1. Install a compatible GitLab version.
2. Configure the necessary storage.
3. Stop services as required by the documented restore procedure.
4. Restore the backup.
5. Restore the required configuration and secrets.
6. Reconfigure GitLab.
7. Start services.
8. Validate projects and repositories.
9. Test Git operations and CI/CD.
10. Verify external integrations.

### Example Restore Command

The backup filename typically contains a backup ID.

A restore command has this general form:

```bash
sudo gitlab-backup restore BACKUP=BACKUP_ID
```

Replace `BACKUP_ID` with the actual backup identifier.

### Important Version Compatibility

GitLab backup restoration generally requires a compatible GitLab version and edition.

You should not assume a backup created by one GitLab version can be restored directly into any other version.

Follow the official upgrade and restore compatibility requirements.

### Why Is Testing Important?

A backup file existing on disk does not prove that it is restorable.

Regular restoration testing is essential.

---

# 17. Understanding GitLab Upgrades

GitLab regularly releases updates containing:

- New features.
- Bug fixes.
- Security fixes.
- Performance improvements.
- Database migrations.

A self-managed administrator must plan and execute upgrades.

### Why Should You Upgrade?

Suppose your GitLab instance is running an old version.

It may contain:

- Known vulnerabilities.
- Unsupported components.
- Bugs.
- Compatibility problems.

Keeping GitLab updated reduces these risks.

### Before Upgrading

Follow this checklist:

```text
1. Check current GitLab version.
2. Review the upgrade path.
3. Read release notes.
4. Check operating system support.
5. Verify available disk space.
6. Create backups.
7. Back up configuration and secrets.
8. Plan downtime if required.
9. Notify users.
```

### Check GitLab Version

```bash
sudo gitlab-rake gitlab:env:info
```

You can also inspect version information through the GitLab interface.

### Upgrade Path

GitLab upgrades may require specific intermediate upgrade stops.

You should not blindly jump from a very old version to the latest version.

The required upgrade path depends on your starting version and GitLab's upgrade guidance.

### Example Upgrade Process

Conceptually:

```text
Current GitLab Version
        |
        v
Check Upgrade Requirements
        |
        v
Create Backup
        |
        v
Install Required Intermediate Version
        |
        v
Run Migrations
        |
        v
Validate Instance
        |
        v
Continue Upgrade
```

### Important

Never perform a major production upgrade without checking the official upgrade path and preparing a tested recovery plan.

---

# 18. Understanding GitLab SSL Configuration

SSL/TLS protects communication between users and GitLab.

For example:

```text
http://gitlab.company.com
```

is HTTP.

Whereas:

```text
https://gitlab.company.com
```

uses HTTPS.

### Why Is HTTPS Important?

Without proper transport encryption, sensitive information may be exposed while being transmitted.

Examples include:

- Login credentials.
- Authentication tokens.
- Project information.
- API requests.
- Git operations over HTTP.

### SSL/TLS Architecture

```text
Browser
   |
   | HTTPS
   |
   v
GitLab Server
   |
   v
Encrypted Communication
```

### Configure HTTPS

In the Linux package installation, GitLab can be configured with:

```ruby
external_url 'https://gitlab.company.com'
```

If your DNS points correctly to the server and the necessary network access is available, the Linux package can be configured to use Let's Encrypt for certificate provisioning.

For example:

```ruby
external_url 'https://gitlab.company.com'

letsencrypt['enable'] = true
```

Then:

```bash
sudo gitlab-ctl reconfigure
```

### Let's Encrypt Requirements

Typically, certificate provisioning requires:

- A valid domain.
- Correct DNS records.
- Public reachability for the required validation method.
- Appropriate firewall configuration.

### Alternative: Existing SSL Certificate

If you already have certificates, GitLab's bundled Nginx can be configured to use them.

The certificate and private key must be placed in appropriate secure locations, and the Nginx settings configured accordingly.

### Important

Never expose your private SSL key.

Also, if TLS terminates at an external load balancer, configure the entire proxy-to-GitLab communication path securely.

---

# 19. Understanding GitLab SMTP Configuration

SMTP is used to send email.

GitLab uses email for notifications and other application communications.

Examples:

- Account confirmation.
- Password reset.
- Issue notifications.
- Merge Request notifications.
- Project invitations.

### What Is SMTP?

SMTP stands for **Simple Mail Transfer Protocol**.

It is a protocol used to send email messages.

### Example SMTP Providers

- Amazon SES.
- Gmail SMTP, subject to account and service requirements.
- Microsoft 365 SMTP, subject to tenant configuration.
- Other email service providers.

### GitLab SMTP Configuration

The Linux package's configuration is generally managed through:

```text
/etc/gitlab/gitlab.rb
```

A simplified illustrative configuration:

```ruby
gitlab_rails['smtp_enable'] = true

gitlab_rails['smtp_address'] = "smtp.example.com"

gitlab_rails['smtp_port'] = 587

gitlab_rails['smtp_user_name'] = "smtp-user"

gitlab_rails['smtp_password'] = "SMTP_PASSWORD"

gitlab_rails['smtp_domain'] = "example.com"

gitlab_rails['smtp_authentication'] = "login"

gitlab_rails['smtp_enable_starttls_auto'] = true
```

Do not use these example values directly.

Use credentials supplied by your email provider.

### Apply Configuration

```bash
sudo gitlab-ctl reconfigure
```

### Test Email

A common test command is:

```bash
sudo gitlab-rails console
```

Then, in the Rails console:

```ruby
Notify.test_email(
  'admin@example.com',
  'GitLab SMTP Test',
  'Testing email configuration'
).deliver_now
```

Use an actual test recipient that you control.

### Why Is SMTP Important?

Without working email delivery, users may miss important notifications and account-related messages.

---

# 20. Understanding GitLab Monitoring

Monitoring helps administrators understand the health and performance of GitLab.

Suppose your GitLab server becomes slow.

Possible causes include:

- High CPU utilization.
- Memory pressure.
- Disk exhaustion.
- Database performance issues.
- Redis problems.
- Background job backlog.
- Runner overload.

Monitoring helps identify these issues.

### Important Metrics

| Metric | What It Indicates |
|---|---|
| CPU Usage | Processor utilization |
| RAM Usage | Memory consumption |
| Disk Usage | Storage consumption |
| Network Traffic | Incoming and outgoing traffic |
| Database Performance | PostgreSQL health |
| Redis Performance | Cache and coordination health |
| Sidekiq Queue | Background job workload |
| Runner Utilization | CI/CD execution capacity |
| HTTP Response Time | Application responsiveness |

### Linux Monitoring Commands

Check CPU and processes:

```bash
top
```

Check memory:

```bash
free -h
```

Check disk usage:

```bash
df -h
```

Check disk usage by directory:

```bash
sudo du -sh /var/opt/gitlab
```

Check running processes:

```bash
ps aux
```

### GitLab Monitoring Features

GitLab installations can use monitoring and observability components such as:

- Prometheus.
- Grafana.
- Exporters.
- Application performance monitoring integrations.

The exact monitoring stack depends on the installation architecture and configuration.

### Why Is Monitoring Important?

It helps you:

- Detect problems early.
- Prevent service outages.
- Plan server capacity.
- Understand CI/CD bottlenecks.
- Investigate performance problems.

---

# 21. Understanding GitLab Logs

Logs help administrators diagnose application and infrastructure problems.

Suppose GitLab is not opening.

You need to investigate which component is failing.

### Important Log Locations

For a Linux package installation, logs are commonly located under:

```text
/var/log/gitlab/
```

Examples:

```text
/var/log/gitlab/nginx/
/var/log/gitlab/gitlab-rails/
/var/log/gitlab/sidekiq/
/var/log/gitlab/postgresql/
/var/log/gitlab/redis/
/var/log/gitlab/gitaly/
```

Exact log paths and files can vary by version and configuration.

### View GitLab Logs

```bash
sudo gitlab-ctl tail
```

View Nginx logs:

```bash
sudo gitlab-ctl tail nginx
```

View Rails logs:

```bash
sudo gitlab-ctl tail gitlab-rails
```

View Sidekiq logs:

```bash
sudo gitlab-ctl tail sidekiq
```

View PostgreSQL logs:

```bash
sudo gitlab-ctl tail postgresql
```

### Why Are Logs Important?

They help diagnose:

- Login errors.
- HTTP errors.
- Database connection failures.
- Background job failures.
- Repository operation problems.
- CI/CD issues.

### Example

Suppose the GitLab interface displays:

```text
502 Bad Gateway
```

Possible causes include:

- GitLab application process is unavailable.
- Nginx cannot communicate with the upstream service.
- Application services are restarting.
- The server is under severe resource pressure.

You should inspect service status and relevant logs instead of randomly restarting every component.

---

# 22. Understanding GitLab Troubleshooting

A GitLab administrator must know how to investigate problems systematically.

Let's examine common issues.

### Problem 1: GitLab Website Is Not Opening

Possible causes:

- Server is stopped.
- Nginx is not running.
- DNS is incorrect.
- Firewall blocks traffic.
- SSL certificate problem.

Check:

```bash
sudo gitlab-ctl status
```

Check ports:

```bash
sudo ss -tulpn
```

Check DNS resolution from a suitable client:

```bash
nslookup gitlab.company.com
```

### Problem 2: 502 Bad Gateway

Possible causes:

- GitLab Rails is unavailable.
- Workhorse or another upstream service is unavailable.
- Application startup is incomplete.
- Resource exhaustion.

Check:

```bash
sudo gitlab-ctl status
```

Inspect:

```bash
sudo gitlab-ctl tail
```

### Problem 3: Git Push Is Failing

Possible causes:

- Authentication failure.
- Incorrect repository URL.
- User lacks permission.
- SSH key problem.
- Protected branch restriction.

Check remote:

```bash
git remote -v
```

Test SSH:

```bash
ssh -T git@gitlab.company.com
```

Check branch protection and project permissions.

### Problem 4: CI/CD Jobs Are Pending

Possible causes:

- No eligible Runner.
- Runner is offline.
- Runner tags do not match.
- Runner is not authorized for the project.
- Concurrency capacity is exhausted.

Check:

```bash
sudo gitlab-runner status
```

Also inspect Runner configuration and GitLab's Runner interface.

### Problem 5: GitLab Is Running Slowly

Possible causes:

- High CPU usage.
- Insufficient RAM.
- Database performance problems.
- Disk I/O bottlenecks.
- Background job backlog.
- Too many concurrent CI/CD jobs.

Check:

```bash
top
```

```bash
free -h
```

```bash
df -h
```

Inspect database and application logs.

### Problem 6: Email Notifications Are Not Working

Possible causes:

- Incorrect SMTP credentials.
- Wrong SMTP port.
- Firewall restrictions.
- TLS configuration problems.
- Provider-side email restrictions.

Inspect Rails logs and test SMTP configuration.

### Troubleshooting Principle

Always follow this order:

```text
Identify the Problem
        |
        v
Check Service Status
        |
        v
Inspect Logs
        |
        v
Check Server Resources
        |
        v
Check Configuration
        |
        v
Apply a Controlled Fix
        |
        v
Verify the Result
```

---

# 23. Understanding GitLab Administration

GitLab Self-Managed administrators are responsible for maintaining the platform.

### Common Administration Responsibilities

1. User management.
2. Group management.
3. Project management.
4. Access control.
5. Server maintenance.
6. Backup and restoration.
7. Upgrades.
8. Security.
9. Monitoring.
10. Troubleshooting.

### User Management

Administrators can manage:

- User accounts.
- Account access.
- User blocking and unblocking.
- Authentication settings.
- Administrative permissions.

### Group Management

Groups help organize users and projects.

For example:

```text
Company
   |
   +-- Engineering
   |      |
   |      +-- Backend
   |      |
   |      +-- Frontend
   |
   +-- DevOps
   |
   +-- QA
```

### Project Management

Administrators and authorized project members can manage:

- Project visibility.
- Members.
- Protected branches.
- CI/CD settings.
- Integrations.
- Repository settings.

### Instance Administration

GitLab administrators may also manage:

- Instance-wide settings.
- Authentication integrations.
- System-wide policies.
- Storage configuration.
- Instance monitoring.

### Important

A GitLab instance administrator is different from a project Maintainer.

A project Maintainer manages project-level resources, while an instance administrator has broader administrative authority.

---

# 24. Understanding Self-Managed GitLab Security

When you operate GitLab yourself, your organization becomes responsible for securing the infrastructure.

This is a major difference from using a fully hosted service.

### Important Security Areas

**1. Operating System Security**

- Apply security updates.
- Disable unnecessary services.
- Restrict administrative access.
- Use firewall rules.

**2. GitLab Security**

- Keep GitLab updated.
- Configure secure authentication.
- Use protected branches.
- Restrict administrator access.

**3. Network Security**

- Use HTTPS.
- Restrict database access.
- Limit SSH exposure.
- Use private networking where appropriate.

**4. Database Security**

- Restrict database access.
- Protect database credentials.
- Maintain backups.
- Monitor database health.

**5. Runner Security**

- Isolate CI/CD workloads.
- Avoid privileged execution unless necessary.
- Restrict access to protected resources.
- Keep Runner software updated.

**6. Secret Management**

- Avoid hardcoded secrets.
- Rotate exposed credentials.
- Use protected variables.
- Consider external secret managers.

**7. Backup Security**

- Encrypt backups.
- Restrict backup access.
- Store copies outside the primary server.
- Test recovery procedures.

### Example Secure Architecture

```text
                  Internet
                     |
                     v
                Firewall
                     |
                     v
              Reverse Proxy
                     |
                     v
              GitLab Server
                     |
          +----------+----------+
          |                     |
          v                     v
      Database              Repository
      Storage               Storage
          |
          v
     Backup Storage

             GitLab CI/CD
                  |
                  v
            Isolated Runner
                  |
                  v
           Deployment Server
```

For larger organizations, these components may be distributed across separate machines or managed services.

---

# 25. Practical Project: Deploy GitLab Self-Managed on AWS EC2

Now let's combine the concepts into a practical architecture.

Our objective is to deploy a self-managed GitLab instance.

### Architecture

```text
               Developer Laptop
                      |
                      |
                      v
             gitlab.company.com
                      |
                      v
                 AWS EC2
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        Nginx       GitLab      PostgreSQL
                    Rails
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
        Redis      Sidekiq      Gitaly
                      |
                      v
                 GitLab Runner
                      |
                      v
                CI/CD Pipeline
                      |
                      v
                Deployment
```

## Step 1: Create an AWS EC2 Instance

Choose:

```text
Operating System:
Supported Ubuntu LTS

Instance Type:
Appropriate general-purpose instance

Storage:
SSD-backed storage

Network:
Public or private access according to requirements
```

For a learning environment, use a small isolated deployment.

For production, perform proper capacity planning.

## Step 2: Configure Security Group

Example inbound rules:

| Port | Purpose | Recommended Access |
|---|---|---|
| 22 | SSH | Your trusted IP or VPN |
| 80 | HTTP | Public only if required |
| 443 | HTTPS | Public or approved network |
| 5050 | Optional registry endpoint | Only if configured and required |

Do not expose database ports or internal GitLab service ports publicly.

The GitLab SSH port may be exposed separately if developers need SSH-based Git access.

## Step 3: Connect to EC2

```bash
ssh -i my-key.pem ubuntu@YOUR_SERVER_IP
```

## Step 4: Install GitLab

Follow the installation process described in Phase 50, Section 6.

Use the official GitLab installation instructions for the selected edition and supported Ubuntu release.

## Step 5: Configure Domain

Create:

```text
gitlab.company.com
```

Point it to your EC2 public IP or appropriate load balancer.

Configure:

```ruby
external_url 'https://gitlab.company.com'
```

## Step 6: Configure SSL

Configure Let's Encrypt or your existing certificate according to your network architecture.

## Step 7: Configure Administrator Access

- Sign in using the initial administrator credentials.
- Change the initial password.
- Configure appropriate authentication.
- Review administrator accounts.

## Step 8: Create a Group

Example:

```text
Company
   |
   +-- Engineering
```

## Step 9: Create an Expense Tracker Project

```text
Company/Engineering/expense-tracker
```

## Step 10: Clone the Project

From your local machine:

```bash
git clone https://gitlab.company.com/company/engineering/expense-tracker.git
```

## Step 11: Configure GitLab Runner

Install and register a Runner.

Use an appropriate executor, such as Docker, for isolated Node.js jobs.

## Step 12: Create CI/CD Pipeline

Create:

```text
.gitlab-ci.yml
```

Example:

```yaml
stages:
  - test
  - build

test:
  stage: test

  image: node:22

  script:
    - npm ci
    - npm test

build:
  stage: build

  image: node:22

  script:
    - npm ci
    - npm run build
```

This example assumes:

- A compatible Runner is registered.
- The Runner supports Docker image execution.
- `package-lock.json` exists.
- `npm test` and `npm run build` scripts exist.

## Step 13: Configure Backups

Create a backup:

```bash
sudo gitlab-backup create
```

Protect and separately store the necessary configuration and secrets files.

## Step 14: Configure Monitoring

Monitor:

- CPU.
- RAM.
- Disk.
- PostgreSQL.
- Redis.
- Sidekiq.
- Runner status.

## Step 15: Test Everything

Verify:

```text
1. GitLab website opens.
2. Login works.
3. Project creation works.
4. Git clone works.
5. Git push works.
6. Merge Requests work.
7. Runner is online.
8. CI/CD pipeline succeeds.
9. Email notifications work.
10. Backup completes successfully.
```

You now have a basic self-managed GitLab environment.

**Production note:** A single EC2 instance is a useful learning architecture, but it is not automatically highly available or disaster-resilient. Production deployment requires tested backups, capacity planning, monitoring, network security, and an appropriate recovery strategy.

---

# 26. Interview Questions and Answers

### Q1. What is GitLab Self-Managed?

GitLab Self-Managed is a deployment model where an organization installs and operates GitLab on its own infrastructure.

### Q2. What is the difference between GitLab.com and GitLab Self-Managed?

GitLab.com is hosted and operated by GitLab, whereas GitLab Self-Managed is installed and maintained by the organization.

### Q3. What is GitLab Omnibus?

GitLab Omnibus is the integrated Linux package that simplifies GitLab installation, configuration, and service management.

### Q4. What is the main GitLab configuration file?

```text
/etc/gitlab/gitlab.rb
```

### Q5. What is `gitlab-ctl reconfigure`?

It applies configuration settings from `gitlab.rb` to the GitLab services managed by the Linux package.

### Q6. What is Nginx used for in GitLab?

Nginx handles incoming web traffic and routes requests to the appropriate GitLab services.

### Q7. What is GitLab Rails?

It is GitLab's main application, built primarily using Ruby on Rails.

### Q8. What is PostgreSQL used for?

It stores structured GitLab application data, including information about users, projects, issues, and permissions.

### Q9. Does PostgreSQL store Git repository objects?

Git repository objects are stored through Git repository storage infrastructure, generally managed by Gitaly, rather than as ordinary PostgreSQL application records.

### Q10. What is Redis used for?

Redis supports caching, coordination, and background processing infrastructure.

### Q11. What is Sidekiq?

Sidekiq is responsible for processing background jobs.

### Q12. What is Gitaly?

Gitaly provides Git repository storage and Git operations for GitLab.

### Q13. What is GitLab Workhorse?

GitLab Workhorse handles certain requests efficiently, including Git-related HTTP traffic and file transfers.

### Q14. What is GitLab Shell?

GitLab Shell supports SSH-based Git operations and integrates them with GitLab authorization.

### Q15. What is GitLab Runner?

GitLab Runner executes CI/CD jobs.

### Q16. What are GitLab Runner executors?

Executors define how jobs are executed. Examples include Shell, Docker, Kubernetes, and SSH.

### Q17. What is GitLab backup?

It is the process of creating backups of GitLab data so the instance can be recovered after data loss or failure.

### Q18. What is the GitLab backup command?

```bash
sudo gitlab-backup create
```

### Q19. What is the GitLab backup directory?

A common Linux package backup directory is:

```text
/var/opt/gitlab/backups/
```

### Q20. Why should we back up `gitlab.rb` and `gitlab-secrets.json`?

They contain important configuration and secret information required for proper recovery.

### Q21. What is RPO?

Recovery Point Objective defines the maximum acceptable amount of data loss measured in time.

### Q22. What is RTO?

Recovery Time Objective defines the target time within which a service should be restored.

### Q23. Why is GitLab upgrading important?

Upgrades provide security fixes, bug fixes, performance improvements, and new features.

### Q24. What is SSL/TLS?

SSL/TLS provides encryption and authentication for network communication.

### Q25. What is SMTP?

SMTP stands for Simple Mail Transfer Protocol. It is used to send email messages.

### Q26. What is GitLab monitoring?

It involves monitoring server resources, application services, databases, background jobs, and Runner health.

### Q27. Where are GitLab logs stored?

For Linux package installations, logs are commonly stored under:

```text
/var/log/gitlab/
```

### Q28. What does a 502 Bad Gateway error indicate?

It generally means the web server or proxy cannot successfully communicate with an upstream application service.

### Q29. Why should GitLab Runners be isolated?

To reduce the risk of untrusted CI/CD jobs compromising the host system, sensitive resources, or production infrastructure.

### Q30. What responsibilities does a GitLab administrator have?

User management, access control, server maintenance, security, backups, upgrades, monitoring, and troubleshooting.

---

# 27. Knowledge Check

Try answering these questions without looking at the notes.

1. What is GitLab Self-Managed?
2. What is the difference between GitLab.com and GitLab Self-Managed?
3. What are the advantages of self-hosting GitLab?
4. What are the responsibilities of a self-managed administrator?
5. What is GitLab architecture?
6. What is Nginx?
7. What is GitLab Rails?
8. What is PostgreSQL used for?
9. What is Redis?
10. What is Sidekiq?
11. What is Gitaly?
12. What is GitLab Workhorse?
13. What is GitLab Shell?
14. What is GitLab Runner?
15. What are the different Runner executors?
16. What are the common GitLab installation methods?
17. What is GitLab Omnibus?
18. What is `/etc/gitlab/gitlab.rb`?
19. What does `gitlab-ctl reconfigure` do?
20. What is the purpose of `external_url`?
21. Why does GitLab use Nginx?
22. Why does GitLab use PostgreSQL?
23. What is the role of Redis?
24. What are background jobs?
25. How do you install GitLab Runner?
26. What is GitLab backup?
27. Which command creates a GitLab backup?
28. Why should configuration files also be backed up?
29. What is GitLab restore?
30. Why must GitLab versions be checked before restoration?
31. What is RPO?
32. What is RTO?
33. Why should GitLab be upgraded?
34. Why is HTTPS important?
35. What is SMTP?
36. How can you monitor GitLab server resources?
37. Where can you find GitLab logs?
38. What can cause a 502 Bad Gateway?
39. Why might CI/CD jobs remain pending?
40. How would you deploy a secure self-managed GitLab instance on AWS EC2?

---

# 28. Final Revision

| Topic | Key Point |
|---|---|
| GitLab Self-Managed | Operate GitLab on your own infrastructure |
| GitLab.com | GitLab-hosted service |
| GitLab Architecture | Multiple services work together |
| Nginx | Handles web traffic |
| GitLab Rails | Main application |
| PostgreSQL | Structured application data |
| Redis | Caching and coordination |
| Sidekiq | Background job processing |
| Gitaly | Git repository storage and operations |
| Workhorse | Efficient request handling |
| GitLab Shell | SSH Git operations |
| GitLab Runner | Executes CI/CD jobs |
| Omnibus | Integrated Linux package |
| `gitlab.rb` | Main configuration file |
| `gitlab-ctl` | Service management utility |
| External URL | Main GitLab application address |
| SSL/TLS | Encrypted communication |
| SMTP | Email delivery |
| Backup | Protects against data loss |
| Restore | Recovers GitLab from backups |
| RPO | Acceptable data-loss window |
| RTO | Target recovery time |
| Monitoring | Tracks application and server health |
| Logs | Help diagnose problems |
| Administration | Manages the GitLab instance |
| Security | Protects infrastructure and application |

---

# Phase 50 Completed

You have now covered GitLab Self-Managed, including:

- GitLab.com vs Self-Managed.
- GitLab architecture.
- Nginx, Rails, PostgreSQL, Redis, Sidekiq, Gitaly.
- GitLab Omnibus.
- Ubuntu installation.
- GitLab configuration.
- Domain and URL configuration.
- SSL/TLS.
- SMTP.
- GitLab Runner installation.
- Backup and restore.
- Upgrades.
- Monitoring and logs.
- Troubleshooting.
- Administration.
- Self-managed security.
- AWS EC2 deployment architecture.

## Next Phase: Phase 51 – Git Internal Architecture

We are now moving from GitLab administration back to the internals of Git itself.

Topics:

1. Understanding Git Internal Architecture.
2. Git's Object Database.
3. Git Blob Objects.
4. Git Tree Objects.
5. Git Commit Objects.
6. Git Tag Objects.
7. SHA-1 and SHA-256 Object IDs.
8. Git Object Storage.
9. Understanding `.git/objects`.
10. Loose Objects.
11. Packfiles.
12. Git Index Internals.
13. Git References.
14. HEAD Internals.
15. How Git Stores File Changes.
16. How Git Creates Commits Internally.
17. How Git Resolves Object References.
18. Git Plumbing vs Porcelain Commands.
19. Inspecting Git Objects.
20. Practical Git Internals Exercises.
21. Interview Questions.

**Next: Phase 51 – Git Internal Architecture.**