# 🧭 IBM Cognos Analytics 12.1.0 — GUI Installation on AWS EC2 (PostgreSQL Content Store)

## 1️⃣ Overview
Describe the overall deployment architecture:
- Components (Cognos Analytics Server, Content Store, Dispatcher, etc.)
- EC2 instance role and sizing (vCPU, RAM, OS)
- PostgreSQL as the content store
- Web access URLs and port mapping (default port 9300)

---

## 2️⃣ Prepare EC2 Instance
Prepare your RHEL instance:
- Update system packages and install dependencies (`unzip`, `tar`, `glibc`, `libXext`, `libXrender`, etc.)
- Adjust firewall and SELinux settings
- Create installation directory and Cognos user
- Confirm network access to RDS PostgreSQL

Example commands:
```bash
sudo dnf update -y
sudo dnf install -y glibc libXext libXrender libXtst libXi unzip tar
sudo systemctl set-default graphical.target
sudo systemctl isolate graphical.target
```

### 👤 Create a Dedicated Cognos User
Before configuring VNC or running the GUI installer, create a non-root `cognos` user for installation and runtime operations.

```bash
# Create group and user
sudo groupadd cognos
sudo useradd -m -g cognos -s /bin/bash cognos

# Set a password (needed for VNC login)
sudo passwd cognos

# Prepare installation directory and assign ownership
sudo mkdir -p /opt/ibm/cognos
sudo chown -R cognos:cognos /opt/ibm/cognos

# (Optional) Allow Cognos user limited sudo access
sudo usermod -aG wheel cognos

# Switch to cognos user for VNC setup or GUI installation
su - cognos
```

---

## 3️⃣ Set Up VNC Remote Desktop
Enable GUI access:
- Install GNOME Desktop Environment and `tigervnc-server`
- Configure VNC for the Cognos user
- Open port 5901 in EC2 security group
- Connect from local viewer securely

Example commands:
```bash
sudo dnf groupinstall "Server with GUI" -y
sudo dnf install -y tigervnc-server
vncpasswd
sudo systemctl enable vncserver@:1
sudo systemctl start vncserver@:1
```

---

## 4️⃣ Upload Cognos Installers
Transfer IBM installation files to EC2:
- Upload `.bin` and `.zip` packages (e.g., `ca_instl_linuxi38664_12.1.0.bin`)
- Verify checksums (`sha256sum`)
- Extract archives into `/opt/ibm/cognos/`

Example:
```bash
scp ca_instl_linuxi38664_12.1.0.bin ec2-user@<ec2-ip>:/tmp/
sha256sum /tmp/ca_instl_linuxi38664_12.1.0.bin
chmod +x /tmp/ca_instl_linuxi38664_12.1.0.bin
```

---

## 5️⃣ Run GUI Installer
Start the GUI installer via VNC:
- Launch `./ca_instl_linuxi38664_12.1.0.bin`
- Choose “IBM Cognos Analytics Server”
- Set installation path and confirm prerequisites
- Verify successful installation message

Example:
```bash
cd /tmp
./ca_instl_linuxi38664_12.1.0.bin
```

---

## 6️⃣ Add PostgreSQL JDBC Driver
Configure PostgreSQL driver for Cognos:
- Download latest JDBC driver (`postgresql-42.x.x.jar`)
- Copy to:
```bash
/opt/ibm/cognos/analytics/drivers/
```
- Confirm permissions and ownership

Example:
```bash
wget https://jdbc.postgresql.org/download/postgresql-42.7.3.jar
sudo mv postgresql-42.7.3.jar /opt/ibm/cognos/analytics/drivers/
sudo chown cognos:cognos /opt/ibm/cognos/analytics/drivers/postgresql-42.7.3.jar
```

---

## 7️⃣ Configure Content Store
Set up the Cognos Content Store:
- Launch IBM Cognos Configuration
- Navigate to: *Data Access → Content Manager → Content Store → Connection*
- Enter PostgreSQL connection string, user, and password
- Test the connection and save configuration

Example PostgreSQL settings:
- Database name: `cognos_content`
- Hostname: `<rds-endpoint>`
- Port: `5432`
- User: `cognos_user`

SQL to create database and user:
```sql
CREATE DATABASE cognos_content;
CREATE USER cognos_user WITH PASSWORD 'StrongPassword123!';
GRANT ALL PRIVILEGES ON DATABASE cognos_content TO cognos_user;
```

---

## 8️⃣ Start Cognos Services
Start and verify services:
- From Configuration GUI: **Actions → Start**
- Or via CLI:
```bash
/opt/ibm/cognos/analytics/bin64/cogconfig.sh -s
```
- Check logs in `/opt/ibm/cognos/analytics/logs/`

Verify running services:
```bash
ps -ef | grep cognos
netstat -tulnp | grep 9300
```

---

## 9️⃣ Access Cognos Portal
Access the web interface:
- URL:
```bash
http://<EC2-public-IP>:9300/bi
```
- Log in with the configured user
- Verify navigation and default dashboards

---

## 🔟 Verify & Optimize
Post-installation validation:
- Check permissions and ownership on `/opt/ibm/cognos`
- Validate content store schema initialization
- Backup configuration and content store
- Enable HTTPS for secure access

Example HTTPS setup (optional):
```bash
/opt/ibm/cognos/analytics/bin64/openssl req -new -x509 -days 365   -keyout /opt/ibm/cognos/analytics/configuration/cert.pem   -out /opt/ibm/cognos/analytics/configuration/cert.pem
```

---
✅ **Installation Complete!**
Access Cognos Analytics 12.1.0 on your EC2 instance via browser and begin configuring users, connections, and reports.
