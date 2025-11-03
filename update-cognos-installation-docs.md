# 🧭 IBM Cognos Analytics 12.1.0 — GUI Installation on AWS EC2 (PostgreSQL Content Store)

## 1️⃣ Overview
This guide walks you through installing IBM Cognos Analytics 12.1.0 on a Red Hat Enterprise Linux (RHEL) EC2 instance using the GUI installer and configuring a PostgreSQL content store.

### Deployment Architecture
- Components: Cognos Analytics Server, Content Store, Dispatcher, and Web Gateway (optional)
- Platform: AWS EC2 (RHEL 8 or 9)
- Database: AWS RDS PostgreSQL (Content Store)
- Access URL: `http://<EC2-public-IP>:9300/bi`

### Installation Files
| File | Description |
|------|--------------|
| `analytics-installer-4.0.8.bin` | IBM Cognos Analytics installer framework providing the GUI installation wizard |
| `ca_srv_lnx86_12.1.0.zip` | IBM Cognos Analytics 12.1.0 server binaries for Linux x86_64 |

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
Transfer both the **installer framework** and **Cognos server package** to your EC2 instance.

**Required Files:**
| File | Description |
|------|--------------|
| `analytics-installer-4.0.8.bin` | Installation framework providing GUI wizard |
| `ca_srv_lnx86_12.1.0.zip` | Cognos Analytics 12.1.0 server binaries for Linux x86_64 |

**Steps:**
1. Upload both files to your EC2 instance:
   ```bash
   scp analytics-installer-4.0.8.bin ca_srv_lnx86_12.1.0.zip ec2-user@<ec2-ip>:/tmp/
   ```
2. Make the installer executable:
   ```bash
   chmod +x /tmp/analytics-installer-4.0.8.bin
   ```
3. Start the GUI installer via VNC:
   ```bash
   cd /tmp
   ./analytics-installer-4.0.8.bin
   ```
4. When prompted, browse to and select:
   ```
   /tmp/ca_srv_lnx86_12.1.0.zip
   ```
5. Follow the wizard to install **IBM Cognos Analytics Server 12.1.0**.

---

## 5️⃣ Run GUI Installer
Start the GUI installer via VNC:
- Launch `./analytics-installer-4.0.8.bin`
- Choose “IBM Cognos Analytics Server”
- Set installation path and confirm prerequisites
- Verify successful installation message

Example:
```bash
cd /tmp
./analytics-installer-4.0.8.bin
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
