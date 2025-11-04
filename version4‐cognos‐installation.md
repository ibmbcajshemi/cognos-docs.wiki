# 🧭 IBM Cognos Analytics 12.1.0 — GUI Installation on AWS EC2 (PostgreSQL Content Store)

## 1️⃣ Install Required Packages and Configure Firewall
```bash
sudo dnf groupinstall -y "Server with GUI"
sudo dnf install -y tigervnc-server perl xorg-x11-xauth xorg-x11-fonts-Type1 xorg-x11-fonts-misc firewalld libnsl
sudo systemctl enable --now firewalld
sudo firewall-cmd --permanent --add-port=5901/tcp
sudo firewall-cmd --permanent --add-port=9300/tcp
sudo firewall-cmd --reload
```

---

## 2️⃣ Create Cognos User and Grant Sudo Privileges
```bash
sudo useradd -m -s /bin/bash cognos
sudo passwd cognos
sudo usermod -aG wheel cognos
```

Verify:
```bash
groups cognos
```
✅ Output should include `wheel`.

---

## 3️⃣ Create VNC Password (Non-Interactive)
```bash
sudo -iu cognos bash -lc 'echo ChangeMeSecure! | vncpasswd -f > ~/.vnc/passwd && chmod 600 ~/.vnc/passwd'
```

Check:
```bash
ls -l /home/cognos/.vnc/passwd
```
Expected:
```
-rw------- 1 cognos cognos 8 Nov  4 04:00 /home/cognos/.vnc/passwd
```

---

## 4️⃣ Map Display :1 to Cognos User
```bash
echo ":1=cognos" | sudo tee /etc/tigervnc/vncserver.users
```

---

## 5️⃣ Define Default VNC Session Settings
```bash
sudo tee /etc/tigervnc/vncserver-config-defaults >/dev/null <<'EOF'
session=gnome
securitytypes=VncAuth
geometry=1600x900
localhost=0
EOF
```

---

## 6️⃣ Configure Systemd Service for VNC
```bash
sudo tee /etc/systemd/system/vncserver@:1.service >/dev/null <<'EOF'
[Unit]
Description=Remote desktop service (VNC)
After=syslog.target network.target

[Service]
Type=forking
ExecStartPre=+/usr/libexec/vncsession-restore %i
ExecStart=/usr/libexec/vncsession-start %i
PIDFile=/run/vncsession-%i.pid
SELinuxContext=system_u:system_r:vnc_session_t:s0

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reexec
sudo systemctl daemon-reload
```

---

## 7️⃣ Enable and Start the VNC Server
```bash
sudo systemctl enable vncserver@:1.service
sudo systemctl start vncserver@:1.service
sudo systemctl status vncserver@:1.service
```

Check listener:
```bash
ss -tulpn | grep 5901
```
✅ Expected:
```
tcp LISTEN 0 5 0.0.0.0:5901 0.0.0.0:* users:(("Xvnc",pid=XXXX,fd=6))
```

---

## 8️⃣ Add AWS Security Group Rule
| Type | Protocol | Port Range | Source | Description |
|------|-----------|-------------|---------|--------------|
| Custom TCP | TCP | **5901** | **Your IP (e.g., 203.0.113.25/32)** | Allow VNC access |

---

## 9️⃣ Connect to the VNC Session (Direct)
Connect your **VNC viewer** directly to:
```
<EC2-public-IP>:5901
```
When prompted, enter the VNC password:  
`ChangeMeSecure!`

---

## 🔟 Run GUI Installer (as cognos user)
Once connected to your GNOME desktop via VNC (logged in as **cognos**):

### 1️⃣ Create the directory and grant ownership to cognos
```bash
sudo mkdir -p /opt/ibm/cognos
sudo chown -R cognos:cognos /opt/ibm/cognos
sudo chmod -R 755 /opt/ibm/cognos
```

Then continue with these steps:

### 2️⃣ Upload the installer files to `/tmp` on your EC2 instance as `ec2-user`:
```bash
scp analytics-installer-4.0.8.bin ca_srv_lnx86_12.1.0.zip ec2-user@<EC2-IP>:/tmp/
```

### 3️⃣ Fix ownership and permissions so `cognos` can execute them:
```bash
sudo chown cognos:cognos /tmp/analytics-installer-4.0.8.bin /tmp/ca_srv_lnx86_12.1.0.zip
sudo chmod +x /tmp/analytics-installer-4.0.8.bin
```

### 4️⃣ Start the GUI installer from within your VNC session (as **cognos**):
```bash
cd /tmp
./analytics-installer-4.0.8.bin
```

When prompted in the GUI:
- Choose **IBM Cognos Analytics Server**
- For package location: `/tmp/ca_srv_lnx86_12.1.0.zip`
- Set installation path: `/opt/ibm/cognos/analytics`

---

### 🪶 Installer Prompt
During installation, you may see this message:
> **The directory `/opt/ibm/cognos/analytics` does not exist. Do you want to create it during installation?**

✅ Click **“Yes”** — this is expected.  
Since you already created and assigned ownership of `/opt/ibm/cognos`, the installer (running as `cognos`) has permission to create `/opt/ibm/cognos/analytics` automatically.  

Then proceed through the wizard until it completes successfully.

---

## 1️⃣1️⃣ Add PostgreSQL JDBC Driver
```bash
wget https://jdbc.postgresql.org/download/postgresql-42.7.3.jar
sudo mv postgresql-42.7.3.jar /opt/ibm/cognos/analytics/drivers/
sudo chown cognos:cognos /opt/ibm/cognos/analytics/drivers/postgresql-42.7.3.jar
```

---

## 1️⃣2️⃣ Configure Content Store

### 🔑 Connect to PostgreSQL RDS Endpoint
Before creating the Cognos database and user, connect to your RDS PostgreSQL instance.

#### 1️⃣ Install the PostgreSQL client
```bash
sudo dnf install -y postgresql
```

#### 2️⃣ Retrieve your RDS credentials from AWS Secrets Manager
1. Go to the **AWS Management Console → Secrets Manager**.  
2. Find the secret associated with your RDS database (it will have a name like `rds!database-psgres-test`).  
3. Click the secret to view its **key/value pairs**, which include:  
   - `"username"` — typically the master username you set during RDS creation (e.g., `postgres`)  
   - `"password"` — the generated or manually set password  

You can also retrieve it via AWS CLI:
```bash
aws secretsmanager get-secret-value --secret-id <your-secret-name> --query 'SecretString' --output text
```

#### 3️⃣ Connect to the RDS PostgreSQL instance
```bash
psql -h database-psgres-test.cxmmkcq2kv5v.us-east-2.rds.amazonaws.com -U postgres -p 5432
```
Enter your RDS password when prompted.  
You should see the `postgres=#` prompt.

---

### 🧩 Create the PostgreSQL Database and User for Cognos
At the `postgres=#` prompt, run:
```sql
CREATE DATABASE cognos_content;
CREATE USER cognos_user WITH PASSWORD 'StrongPassword123!';
GRANT ALL PRIVILEGES ON DATABASE cognos_content TO cognos_user;
```

Then configure proper schema privileges:
```sql
-- Make sure the app user can connect to the DB
GRANT CONNECT ON DATABASE cognos_content TO cognos_user;

-- Work inside the target DB
\c cognos_content

-- Let the app user use and CREATE in the public schema
GRANT USAGE, CREATE ON SCHEMA public TO cognos_user;

-- (Optional but fine) ensure DB-level privileges too
GRANT ALL PRIVILEGES ON DATABASE cognos_content TO cognos_user;

-- Verify
\dn+ public
```

✅ Verify connection:
```bash
psql -h database-psgres-test.cxmmkcq2kv5v.us-east-2.rds.amazonaws.com -U cognos_user -d cognos_content -p 5432
```

If you reach the `cognos_content=>` prompt, the database and user are ready for Cognos.

---

## 1️⃣3️⃣ Start Cognos Services
Start from the Configuration GUI (**Actions → Start**)  
or via CLI (as **cognos**):
```bash
/opt/ibm/cognos/analytics/bin64/cogconfig.sh -s
```

Check service status:
```bash
ps -ef | grep cognos
netstat -tulnp | grep 9300
```

Logs:
```
/opt/ibm/cognos/analytics/logs/
```

Access in a browser:
```
http://<EC2-public-IP>:9300/bi
```

---

✅ **Cognos GUI installation and VNC configuration are complete!**  
You can now use the VNC desktop to manage Cognos, verify the PostgreSQL content store, and access the Cognos Analytics web interface via port **9300**.
