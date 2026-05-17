# Google Cloud VM + Fast API Deployment Guide 🚀

## Objective

Deploy a simple FastAPI backend application inside a Google Cloud Virtual Machine.

After completing this project:

- Understand Google Cloud VM basics
- Learn Linux server handling
- Install Python and FastAPI
- Run backend APIs on the internet
- Access APIs using public IP
- Understand cloud deployment workflow

---

# Technologies Used

| Technology | Purpose |
| --- | --- |
| Google Cloud | Cloud Platform |
| Compute Engine | Virtual Machine Service |
| Ubuntu | Linux Operating System |
| Python | Programming Language |
| FastAPI | Backend Framework |
| Uvicorn | ASGI Server |

---

# What is a VM?

A VM (Virtual Machine) is a computer running inside the cloud.

Using Google Cloud VM:

- CPU
- RAM
- Storage
- Operating System
- Network

are provided virtually by Google.

Google Cloud VM service name:

## Google Compute Engine

---

# Project Architecture

```
User Browser
      ↓
Public IP Address
      ↓
Google Cloud VM
      ↓
Ubuntu Linux Server
      ↓
FastAPI Application
      ↓
API Response
```

---

# STEP 1 — Create Google Cloud Account

## Open Google Cloud Console

Website:

https://console.cloud.google.com/

---

## Login

Login using Gmail account.

---

# STEP 2 — Create New Project

## Procedure

1. Click project dropdown
2. Click "NEW PROJECT"
3. Enter project name

Example:

```
fastapi-project
```

1. Click "CREATE"

---

# STEP 3 — Enable Billing

Google Cloud requires billing enabled.

Usually Google provides:

- Free Trial Credits
- Free Tier Usage

---

# STEP 4 — Open Compute Engine

## Navigation

Search:

```
Compute Engine
```

Click:

```
VM Instances
```

---

# STEP 5 — Enable Compute Engine API

If prompted:

Click:

```
ENABLE
```

Wait for initialization.

---

# STEP 6 — Create VM Instance

## Click

```
CREATE INSTANCE
```

---

# STEP 7 — Configure VM

Use beginner-friendly settings.

| Setting | Value |
| --- | --- |
| Name | backendapi-vm |
| Region | Nearest Region |
| Zone | Default |
| Machine Type | e2-micro |
| Operating System | Ubuntu |
| Version | Ubuntu 22.04 LTS |

---

# STEP 8 — Firewall Configuration

Enable:

- Allow HTTP traffic
- Allow HTTPS traffic

This allows internet access.

---

# STEP 9 — Create VM

Click:

```
CREATE
```

Wait 30–60 seconds.

---

# STEP 10 — Connect to VM Using SSH

After VM starts:

Click:

```
SSH
```

Browser terminal opens.

Now connected to Linux server.

---

# STEP 11 — Linux Basics Commands

Run:

```bash
pwd
ls
whoami
uname -a
```

## Explanation

| Command | Purpose |
| --- | --- |
| pwd | Current directory |
| ls | List files |
| whoami | Current user |
| uname -a | System information |

---

# STEP 12 — Update Ubuntu Packages

Run:

```bash
sudo apt update
```

Then:

```bash
sudo apt upgrade -y
```

## Explanation

- Updates package list
- Installs latest security updates

---

# Common Ubuntu Error

Sometimes:

```
Could not get lock
```

appears.

## Reason

Background update process is already running.

---

# Fix Lock Error

## Stop apt Process

```bash
sudo killall apt apt-get
```

---

## Remove Lock Files

```bash
sudo rm -f /var/lib/apt/lists/lock
```

```bash
sudo rm -f /var/cache/apt/archives/lock
```

---

## Reconfigure Packages

```bash
sudo dpkg --configure -a
```

---

## Update Again

```bash
sudo apt update
```

---

# STEP 13 — Install pip

## Command

```bash
sudo apt install python3-pip -y
```

---

# STEP 14 — Verify pip

```bash
pip3 --version
```

Expected:

```
pip 22.x.x
```

---

# STEP 15 — Create FastAPI Project Folder

```bash
mkdir fastapi-app
```

Move inside folder:

```bash
cd fastapi-app
```

---

# STEP 16 — Create FastAPI File

Create file:

```bash
nano main.py
```

---

# STEP 17 — FastAPI Backend Code

Paste this code:

```python
from fastapi import FastAPI

app = FastAPI()

@app.get("/")
def home():
    return {
        "message": "FastAPI deployed successfully in Google Cloud VM"
    }

@app.get("/about")
def about():
    return {
        "about": "This is my first cloud backend deployment"
    }
```

---

# STEP 18 — Save nano File

## Save Process

```
CTRL + O
ENTER
CTRL + X
```

---

# STEP 19 — Install FastAPI

Install FastAPI and Uvicorn:

```bash
pip3 install fastapi uvicorn
```

## Explanation

| Package | Purpose |
| --- | --- |
| fastapi | Backend framework |
| uvicorn | ASGI server |

---

# Important Note About Uvicorn

Sometimes Linux cannot detect the `uvicorn` command globally.

Error example:

```
Command 'uvicorn' not found
```

This happens because pip installs packages inside:

```
/home/USERNAME/.local/
```

## Correct Solution

Instead of:

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

Use:

```bash
python3 -m uvicorn main:app --host 0.0.0.0 --port 8000
```

This directly runs uvicorn using Python.

---

# STEP 20 — Run FastAPI Server

```bash
uvicorn main:app --host 0.0.0.0 --port 8000
```

---

# Understanding Command

| Part | Meaning |
| --- | --- |
| main | Python file name |
| app | FastAPI object |
| 0.0.0.0 | Public access |
| 8000 | Port number |

---

# Expected Output

```
Uvicorn running on http://0.0.0.0:8000
```

Server running successfully.

---

# STEP 21 — Configure Firewall

Google Cloud blocks custom ports by default.

Need to open:

```
Port 8000
```

Otherwise browser cannot access backend.

---

# Firewall Rule Creation

## Navigation

```
VPC Network → Firewall
```

OR

```
Compute Engine → Firewall Rules
```

---

# Create Firewall Rule

Click:

```
CREATE FIREWALL RULE
```

---

# Correct Firewall Configuration

| Field | Value |
| --- | --- |
| Name | allow-fastapi |
| Network | default |
| Priority | 1000 |
| Direction | Ingress |
| Action | Allow |
| Targets | All instances in network |
| Source IPv4 ranges | 0.0.0.0/0 |
| Protocols and Ports | tcp:8000 |

---

# Explanation

| Setting | Purpose |
| --- | --- |
| Ingress | Incoming traffic |
| tcp:8000 | Opens FastAPI port |
| 0.0.0.0/0 | Allow internet access |

---

# Firewall Importance

Without firewall rule:

- FastAPI server may run correctly
- Browser still cannot access application

Because Google Cloud blocks external traffic by default.

---

# Verify Firewall Rule

After creating rule:

1. Start FastAPI server
2. Copy VM external IP
3. Open browser

Example:

```
http://34.xx.xx.xx:8000
```

---

# STEP 22 — Get External IP

Go to:

```
VM Instances
```

Copy:

```
External IP
```

Example:

```
34.xx.xx.xx
```

---

# STEP 23 — Access FastAPI Application

Open browser:

```
http://EXTERNAL_IP:8000
```

Example:

```
http://34.xx.xx.xx:8000
```

---

# Expected JSON Output

```json
{
  "message": "FastAPI deployed successfully in Google Cloud VM"
}
```

---

# STEP 24 — Access Swagger API Docs

FastAPI automatically creates API documentation.

Open:

```
http://EXTERNAL_IP:8000/docs
```

---

# Swagger Documentation

Features:

- API Testing
- Endpoint Information
- Request Body Testing
- Response Checking

---

# STEP 25 — Run FastAPI in Background

Current issue:

If terminal closes → server stops.

---

# Background Execution

Run:

```bash
nohup uvicorn main:app --host 0.0.0.0 --port 8000 &
```

---

# Check Running Process

```bash
ps aux | grep uvicorn
```

---

# Stop FastAPI Server

```bash
pkill -f uvicorn
```

---

# Important Linux Commands

| Command | Purpose |
| --- | --- |
| pwd | Present working directory |
| ls | List files |
| cd | Change directory |
| mkdir | Create folder |
| nano | Edit file |
| sudo | Admin permission |
| apt | Package installer |
| pip3 | Python package installer |

---

# Common Errors and Solutions

## Error 1

```
pip3: command not found
```

### Reason

Python pip not installed.

### Solution

```bash
sudo apt update
sudo apt install python3-pip -y
```

---

## Error 2

```
Could not get lock
```

### Reason

Ubuntu automatic update process already running.

### Solution

```bash
sudo killall apt apt-get
sudo rm -f /var/lib/apt/lists/lock
sudo rm -f /var/cache/apt/archives/lock
sudo dpkg --configure -a
sudo apt update
```

---

## Error 3

```
Package 'python3-pip' has no installation candidate
```

### Reason

Ubuntu package list not updated properly.

### Solution

```bash
sudo apt update
sudo add-apt-repository universe
sudo apt update
sudo apt install python3-pip -y
```

---

## Error 4

```
Command 'uvicorn' not found
```

### Reason

Linux PATH variable cannot detect uvicorn executable.

### Correct Solution

Use:

```bash
python3 -m uvicorn main:app --host 0.0.0.0 --port 8000
```

---

## Error 5

Browser not opening.

### Reason

Firewall rule missing.

### Solution

Open Google Cloud Firewall:

```
tcp:8000
```

---

## Error 6

```
Error loading ASGI app
```

### Reason

Incorrect FastAPI code inside `main.py`.

### Solution

Check:

```python
from fastapi import FastAPI

app = FastAPI()
```

must exist.

---

# Learning Outcomes

After this project:

- Learned Google Cloud basics
- Learned Linux server handling
- Learned VM deployment
- Learned FastAPI backend hosting
- Learned firewall configuration
- Learned cloud networking basics

---

# Real Industry Concepts Learned

| Concept | Usage |
| --- | --- |
| VM | Cloud Infrastructure |
| SSH | Remote Server Access |
| FastAPI | Backend Development |
| Firewall | Security |
| Public IP | Internet Access |
| Linux | Server Administration |

---

# Future Improvements

Next learning steps:

1. GitHub deployment
2. Docker
3. Nginx
4. Domain setup
5. HTTPS SSL
6. CI/CD pipeline
7. Cloud Run
8. Kubernetes

---

# Conclusion

Successfully deployed a FastAPI backend application inside Google Cloud VM using Ubuntu Linux.

This project demonstrates:

- Cloud deployment
- Linux administration
- Backend hosting
- Public API deployment
- Basic DevOps workflow

This is an important beginner project for:

- Backend Development
- DevOps
- Cloud Engineering
- Site Reliability Engineering

---

# References

## Google Cloud

https://cloud.google.com/

## FastAPI

https://fastapi.tiangolo.com/

## Uvicorn

https://www.uvicorn.org/

## Ubuntu Documentation

https://ubuntu.com/tutorials
