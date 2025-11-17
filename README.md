# Jenkins Freestyle Project — Beginner CI/CD Project (Amazon Linux 2023)

This project introduces you to the fundamentals of **Jenkins** and **Continuous Integration/Continuous Delivery (CI/CD)** using a simple **Jenkins Freestyle Job**.  
The goal is to help beginners understand how Jenkins automates builds, integrates with Git, and executes basic shell commands.

This README is fully optimized for **Amazon Linux 2023**, ensuring all installation steps and commands work correctly.

---

## 📘 Introduction to CI/CD

### Continuous Integration (CI)
- Developers continuously integrate code into a shared repository  
- Automated builds help detect issues early  
- Improves software quality  

### Continuous Delivery (CD)
- Ensures code is always in a deployment-ready state  
- Automates testing and packaging  
- Reduces release failures  

---

## 🚀 What is Jenkins?

Jenkins is an open-source automation tool widely used for:

- Automating builds  
- Running tests  
- Deploying applications  
- Orchestrating CI/CD pipelines  

Key Features:
- Large plugin ecosystem  
- Supports both Freestyle and Pipeline jobs  
- Integrates with Git, Docker, Kubernetes, AWS, and more  
- Easy to customize and extend  

---

## 🔧 Project Prerequisites

Before beginning, ensure you have:

- An **Amazon Linux 2023 EC2 Instance**
- **Jenkins installed** (instructions below)
- **Git installed**
- A **GitHub repository**
- Basic Linux command experience
- Internet access

---

## 🛠 Installing Jenkins on Amazon Linux 2023

Amazon Linux 2023 uses **dnf**, and installation differs from Ubuntu.  
Follow these correct steps:

### 1. Update System Packages
```bash
sudo dnf update -y
```

### 2. Install Java (Required for Jenkins)
```bash
sudo dnf install java-17-amazon-corretto -y
```

Verify:
```bash
java -version
```

### 3. Add Jenkins Repository
```bash
sudo wget -O /etc/yum.repos.d/jenkins.repo \
https://pkg.jenkins.io/redhat-stable/jenkins.repo

sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
```

### 4. Install Jenkins
```bash
sudo dnf install jenkins -y
```

### 5. Start and Enable Jenkins Service
```bash
sudo systemctl enable jenkins
sudo systemctl start jenkins
```

Check status:
```bash
sudo systemctl status jenkins
```

### 6. Retrieve Initial Admin Password
```bash
sudo cat /var/lib/jenkins/secrets/initialAdminPassword
```

### 7. Access Jenkins from Your Browser
```
http://http://52.206.16.81:8080
```

---

## 🧰 Install Git on Amazon Linux 2023

Git is **not preinstalled**, and Jenkins will fail without it.

Install Git:
```bash
sudo dnf install git -y
git --version
```

Restart Jenkins:
```bash
sudo systemctl restart jenkins
```

---

## 📁 Step 1: Create Your First Freestyle Job

1. From Jenkins Dashboard → **New Item**  
2. Enter a job name (e.g., `simple-build-job`)  
3. Select **Freestyle Project**  
4. Click **OK**

---

## 🔗 Step 2: Connect Jenkins to GitHub

Inside your job:

### Source Code Management → Git  
Add your repo URL:
```
https://github.com/FIDMANN-TECH/VERSION-CONTROL-MINIPROJECT.git
```

If private → add credentials.

### Branch to build:
```
main
```

---

## ⚙️ Step 3: Add a Simple Build Step

Under **Build → Execute Shell**, add:
```bash
echo "Starting Simple Jenkins Build..."
echo "Repository cloned successfully!"
ls -al
```

Save the job.

---

## ▶️ Step 4: Run the Build

Click **Build Now**, then open **Console Output** to verify success.

Expected output:
```
Starting Simple Jenkins Build...
Repository cloned successfully!
-rw-r--r-- README.md
```

---

## 📸 Recommended Screenshots

- Jenkins unlock screen  
- Dashboard  
- Freestyle job setup  
- Git SCM configuration  
- Build step  
- Console output (successful build)  

---

## 🛑 Troubleshooting

### ❗ Issue 1: Jenkins Hangs During Git Clone
**Cause:** Git not installed  
**Fix:**
```bash
sudo dnf install git -y
sudo systemctl restart jenkins
```

### ❗ Issue 2: Build Fails Due to `master` Branch
**Cause:** GitHub uses `main`, Jenkins defaults to `master`  
**Fix:**  
Set **Branch to build** = `main`

---

## 🎉 Conclusion

You have successfully:

✔ Installed Jenkins on Amazon Linux 2023  
✔ Installed Git  
✔ Created a Freestyle Job  
✔ Connected Jenkins to GitHub  
✔ Executed a simple automated build  
✔ Resolved common Jenkins errors  


## Below are screenshots of workflow:

![created-security-grp](./img/01_security_group_port_8080.png)
![public-ec2-instance-launch](./img/02_ec2_instance_public_ip.png)
![ssh-ec2-instance](./img/03_ec2_instance_ssh_no_jenkins.png)
![java17-installed](./img/04_ec2_update_installed_java_17.png)
![jenkins-installed](./img/05_jenkins_installed.png)
![jenkins-start-enabled-status](./img/06_jenkins_enabled_start_status.png)
![ec2-ip-8080-link](./img/07_ec2_ip_8080.png)
![cat-default-passwrd](./img/08_jenkins_default_passwrd.png)
![suggested-plugin-page](./img/09_suggested_plugins.png)
![first-job-configure](./img/10_first_job_config.png)
![build-hanging](./img/11_build_hang.png)
![git-install](./img/12_git_installed_ec2_instance.png)
![git-version](./img/13_git_version_installed.png)
![git-clone-ec2-success](./img/14_git_clone_worked_ec2_instance.png)
![firt-job-failed](./img/15_first_freestyle_project_failed.png)
![reason-build-failed-output](./img/16_jenkins_console_output.png)
![first-job-success](./img/17_jenkins_firstfreestyle_project_sucess.png)