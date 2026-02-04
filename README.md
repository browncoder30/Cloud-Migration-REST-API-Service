# ☁️ Cloud Migration REST API Service

The **Cloud Migration REST API Service** implements the REST API layer for the Cloud Migration Tool. It acts as the **core orchestration engine** responsible for managing and executing end-to-end cloud migration workflows.

This service enables users to migrate on-premises workloads—running on **bare metal or virtual machines**—to **public cloud environments** in a controlled, asynchronous, and customizable manner.

---

## 🏗 Architecture

![Cloud Migration REST API Architecture](images/Migration_REST_API.jpg)

---

## 🎯 Purpose

The Cloud Migration Tool is designed to simplify the migration of existing on-prem workloads to the cloud. The REST API Service provides the backend engine that coordinates inspection, planning, customization, and execution of migrations.

---

## 🔑 Key Capabilities

The Cloud Migration REST API Service enables users to:

1. **Inspect source systems**
   Analyze system artifacts including:

   * Operating system details

   * Users and groups

   * Installed packages

   * System patterns

   * Configuration files

   * Managed and unmanaged files

   * Running services

2. **Customize inspections**
   Narrow down and select specific artifacts to migrate.

3. **Inject system-specific artifacts**
   Replace items such as SSL certificates that differ between source and target systems.

4. **Export inspection results to Salt states**
   Generate Salt states that will be applied on the target virtual machine.

5. **Create and execute migration plans**
   Define cloud-specific configurations, including:

   * Target VM image ID
   * Network configuration
   * Security groups
   * SSH keys
   * Storage
   * Salt state exports

   Once a migration plan is created, the migration process **automatically starts in the background** and runs asynchronously.

---

## 📌 API Examples

Example REST API requests using `curl` can be found here:

📄 [`doc/curl_examples.txt`](doc/curl_examples.txt)

---

## 🧑‍💻 Development Environment

The Cloud Migration REST API Service is built using the **Ruby on Rails** framework.

### ✔ Tested Environment

* **Ruby**: 2.5.8
* **OS**: openSUSE Leap 15.2

---

## ⚙️ Local Development Setup

Follow the steps below to set up a local development environment:

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/Username/cloud-migration.git
cd cloud-migration
```

---

### 2️⃣ Install Required Packages

Install the following dependencies:

* `ruby-devel`
* `ruby2.5-rubygem-rails-5_1`
* `sqlite3`
* `sqlite3-devel`
* `ruby2.5-rubygem-execjs`
* `make`
* `gcc`
* `gcc-c++`
* `go`
* `zlib-devel`

---

### 3️⃣ Install Ruby Gems

```bash
bundle install --path vendor
```

---

### 4️⃣ Initialize the Database

```bash
rails db:migrate
rails db:seed
```

---

### 5️⃣ Configure Delayed Job Service

Create a systemd service file:

📄 `/etc/systemd/system/cloud-migration-delayed-job.service`

```ini
[Unit]
Description=Cloud Migration Delayed Job service.

[Service]
Type=forking
User=root
Group=root
Environment=RAILS_ENV=development
WorkingDirectory={{ cloud_migration_install_dir }}
ExecStart={{ cloud_migration_install_dir }}/bin/delayed_job start --pid-dir=/tmp/pids/
ExecStop={{ cloud_migration_install_dir }}/bin/delayed_job stop --pid-dir=/tmp/pids/
TimeoutSec=120
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```

🔁 Replace `{{ cloud_migration_install_dir }}` with the **absolute path** to the project root directory.

---

### 6️⃣ Start the REST API Server

```bash
./bin/restart_server.sh
```

> ⚠️ **Important:**
> You must restart the server every time you make changes to the codebase.

---
