
# 🎭🔧 Puppet Automation Guide

![Puppet](https://img.shields.io/badge/Puppet-6+-F0157A?logo=puppet\&style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-Repository-black?logo=github\&style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 📖 Table of Contents

1. [🚀 Introduction](#-introduction)
2. [⚙️ Prerequisites](#-prerequisites)
3. [📂 Project Structure](#-project-structure)
4. [🛠️ Getting Started](#-getting-started)
5. [🎯 Manifests & Modules](#-manifests--modules)
6. [💻 Common Puppet Commands](#-common-puppet-commands)
7. [🗂️ Nodes & Environments](#-nodes--environments)
8. [🤖 Automation Examples](#-automation-examples)
9. [📦 Best Practices](#-best-practices)
10. [🐞 Troubleshooting](#-troubleshooting)
11. [📄 License](#-license)

---

## 🚀 Introduction

Puppet is an **open-source configuration management tool** used to automate infrastructure management:

* ⚡ Automate provisioning and configuration of servers
* 🖥️ Maintain consistent infrastructure across environments
* 🔄 Orchestrate complex workflows
* 👥 Enable collaboration between DevOps teams
* 🛡️ Ensure compliance and security

---

## ⚙️ Prerequisites

Before using these Puppet manifests and modules, ensure you have:

* 🛠️ Puppet installed (`v6+`)
* 💻 Linux control node and agent nodes
* 🖥️ SSH access between Puppet master and agents
* 📂 Proper directory structure for manifests and modules

---

## 📂 Project Structure

```
puppet-project/
├── manifests/          # 📝 Main Puppet manifests
│   └── site.pp
├── modules/            # 🎯 Reusable modules
│   ├── apache/
│   │   ├── manifests/
│   │   └── templates/
│   ├── users/
│   └── nagios/
├── environments/
│   ├── production/
│   └── development/
├── hiera/              # 🔧 Key-value configuration data
│   └── common.yaml
└── README.md           # 📖 Documentation
```

---

## 🛠️ Getting Started

1. **Clone the repository:**

```bash
git clone https://github.com/<username>/<repo>.git
cd puppet-project
```

2. **Test Puppet syntax:**

```bash
puppet parser validate manifests/site.pp
```

3. **Apply manifests on agent nodes:**

```bash
puppet apply manifests/site.pp
```

4. **Check node status:**

```bash
puppet agent --test
```

---

## 🎯 Manifests & Modules

### Manifests

* `site.pp` → Main entry point defining node configurations
* `nodes.pp` → Node-specific configurations

### Modules

* **apache** → Installs and configures Apache/Nginx
* **users** → Manages user accounts and groups
* **nagios** → Installs and configures Nagios agents and checks

**Example: Using a Module in Manifest**

```puppet
node 'webserver.example.com' {
  include apache
  include users
}
```

---

## 💻 Common Puppet Commands

| Command                          | Emoji | Description               |
| -------------------------------- | ----- | ------------------------- |
| `puppet --version`               | 🏷️   | Check Puppet version      |
| `puppet parser validate site.pp` | 🔍    | Validate manifest syntax  |
| `puppet apply site.pp`           | 🚀    | Apply manifests locally   |
| `puppet agent --test`            | 🖥️   | Test Puppet agent run     |
| `puppet module install <module>` | 📦    | Install external modules  |
| `puppet resource <type>`         | 🛠️   | Inspect resources on node |
| `puppet cert list`               | 🔑    | Check Puppet certificates |

---

## 🗂️ Nodes & Environments

**Node Definition Example (site.pp):**

```puppet
node 'web1.example.com' {
  include apache
  include users
}

node 'db1.example.com' {
  include mysql
  include users
}
```

**Environment Setup:**

* `production/` → Stable environment
* `development/` → Testing and development environment
* Use Hiera for environment-specific variables

---

## 🤖 Automation Examples

### 1️⃣ Install Apache Web Server

```puppet
class apache {
  package { 'apache2':
    ensure => installed,
  }

  service { 'apache2':
    ensure => running,
    enable => true,
  }

  file { '/var/www/html/index.html':
    ensure  => file,
    content => "<h1>Welcome to Puppet Managed Server</h1>",
  }
}
```

### 2️⃣ Create Users

```puppet
class users {
  user { 'devuser':
    ensure     => present,
    managehome => true,
    shell      => '/bin/bash',
  }

  group { 'devgroup':
    ensure => present,
  }
}
```

### 3️⃣ Configure Nagios Agent

```puppet
class nagios {
  package { 'nagios-nrpe-server':
    ensure => installed,
  }

  service { 'nagios-nrpe-server':
    ensure => running,
    enable => true,
  }
}
```

---

## 📦 Best Practices

* 🌱 Use **modules** for reusable configuration
* 🔧 Use **Hiera** for externalized variables
* 🔄 Keep manifests **idempotent**
* 🔒 Manage secrets via Puppet Vault
* 📝 Document node and module responsibilities

---

## 🐞 Troubleshooting

* `Could not retrieve catalog` → Check Puppet Master connectivity
* `Syntax error` → Validate manifest with `puppet parser validate`
* `Service not running` → Verify system service and permissions
* Certificates issues → Use `puppet cert list` and `puppet agent --test`

---

## 📄 License

MIT License © 2025 🛡️

---

✨ **Automate Everything with Puppet!** 🎭💻⚡🔧🌐

---

