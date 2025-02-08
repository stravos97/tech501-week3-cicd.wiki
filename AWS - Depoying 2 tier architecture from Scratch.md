# Setting Up a Two-Tier Architecture in AWS: A Complete Beginner's Guide

## Before You Begin

### Understanding AWS and Two-Tier Architecture

#### What is AWS EC2?
Amazon Elastic Compute Cloud (EC2) is like having a virtual computer in the cloud. We'll be creating two of these virtual computers:
1. One for our web application (App Instance)
2. One for our database (Database Instance)

#### Why Two Separate Instances?
Think of it like having two separate computers:
- One computer (App Instance) runs your website
- Another computer (Database Instance) stores all your data
This separation makes your application:
- More secure (database is isolated)
- Easier to maintain (can update each part separately)
- More reliable (problems with one don't affect the other)

#### How They Work Together
```
[Users] → [App Instance (Your Website)] → [Database Instance (MongoDB)]
   ↑           Port 80/3000                    Port 27017
   |
Access through
public IP
```

## Part 1: Setting Up the Database Instance

### 1. Creating Your First EC2 Instance (Database)

#### A. Getting to EC2
1. Log into AWS Console
2. Select "Ireland" region (eu-west-1) from the top right
   - Why Ireland? It provides good performance for European users

#### B. Launch an Instance
1. Click "Launch Instance" button
2. Name your instance (e.g., "my-database-instance")

#### C. Choose Your Instance Settings
1. **Select Amazon Machine Image (AMI)**
   - Choose "Ubuntu 22.04 LTS"
   - Why? It's stable, well-supported, and regularly updated
   ![](images/aws-ec2-t3micro-ubuntu.png)

2. **Instance Type**
   - Select "t3.micro"
   - Why? It's:
     * Free tier eligible
     * Sufficient for learning and testing
     * Good balance of CPU and memory

3. **Key Pair**
   - Use your existing SSH key
   - Why? This is how you'll securely connect to your instance
   ![](images/aws-ssh-key-selection.png)

4. **Network Settings**
   - Keep default VPC
   - Create new security group
   - Name it "database-security-group"

5. **Configure Security Group Rules**
   These are like a firewall - they control what traffic can reach your instance
   - Allow SSH (Port 22)
     * Why? For connecting to your instance
     * Source: Your IP
   - Allow Custom TCP (Port 27017)
     * Why? This is MongoDB's port
     * Source: Custom (We'll set this to your App Instance's security group later)
   ![](images/aws-security-group-mongodb.png)

6. Click "Launch Instance"

### 2. Connecting to Your Database Instance

#### A. Find Your Instance's IP
1. Go to EC2 Dashboard
2. Click "Instances"
3. Find your instance
4. Copy the "Public IPv4 address"

#### B. Connect via SSH
```bash
ssh ubuntu@<Your-Database-Public-IP>
```
Replace `<Your-Database-Public-IP>` with the IP you copied
![](images/aws-ssh-connection.png)

### 3. Setting Up MongoDB

#### A. Update Your System
```bash
sudo apt-get update && sudo apt-get upgrade -y
```
Why? Ensures you have the latest security updates

#### B. Install MongoDB
Follow these steps carefully:
```bash
# Import MongoDB public key
curl -fsSL https://pgp.mongodb.com/server-7.0.asc | \
   sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg \
   --dearmor

# Add MongoDB repository
echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | \
   sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list

# Update package list
sudo apt-get update

# Install MongoDB
sudo apt-get install -y mongodb-org
```
![](images/mongo-installation.png)

#### C. Configure MongoDB
1. Edit MongoDB config:
```bash
sudo vi /etc/mongod.conf
```

2. Find the `bindIp` line and change it:
```yaml
# network interfaces
net:
  port: 27017
  bindIp: 0.0.0.0
```
Why? This allows connections from your App Instance
![](images/mongo-bindip-config.png)
![](images/mongo-config-changes.png)

#### D. Start MongoDB
```bash
sudo systemctl start mongod
sudo systemctl enable mongod
sudo systemctl status mongod
```
- `start`: Starts MongoDB now
- `enable`: Makes MongoDB start automatically on reboot
- `status`: Checks if MongoDB is running correctly

## Part 2: Setting Up the App Instance

### 1. Create Second EC2 Instance (App)

Follow the same steps as before, but with these differences:
1. Name it "my-app-instance"
2. Create new security group "app-security-group" with:
   - SSH (Port 22) - Your IP
   - HTTP (Port 80) - Anywhere
   - Custom TCP (Port 3000) - Anywhere
   ![](images/aws-ec2-allow-ssh-http.png)
   ![](images/aws-enable-port3000.png)

### 2. Connect to App Instance
```bash
ssh ubuntu@<Your-App-Public-IP>
```
![](images/aws-ssh-into-instance2.png)

### 3. Setting Up the Application

#### A. Update System
```bash
sudo apt-get update && sudo apt-get upgrade -y
```

#### B. Install NGINX
```bash
sudo apt-get install nginx -y
sudo systemctl status nginx
```
Why NGINX? It's a web server that will:
- Direct traffic to your Node.js app
- Handle multiple connections efficiently
- Provide basic security
![](images/nginx-installation.png)

#### C. Configure NGINX
1. Edit configuration:
```bash
sudo vi /etc/nginx/sites-available/default
```

2. Replace the location section with:
```nginx
location / {
    proxy_pass http://localhost:3000;
    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection 'upgrade';
    proxy_set_header Host $host;
    proxy_cache_bypass $http_upgrade;
}
```
Why? This tells NGINX to forward web traffic to your Node.js app
![](images/Pasted%20image%2020250205150043.png)

3. Apply changes:
```bash
sudo systemctl restart nginx
```

#### D. Install Node.js
```bash
# Add NodeSource repository
sudo DEBIAN_FRONTEND=noninteractive bash -c "curl -fsSL https://deb.nodesource.com/setup_20.x | bash -"

# Install Node.js and npm
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y nodejs
sudo apt-get install npm
```

Verify installation:
```bash
node -v
npm -v
```

If you see version errors:
![](images/node-wrong-version-error.png)
Follow the uninstall/reinstall steps in the error message

### 4. Connect to Database

Set up database connection:
```bash
export DB_HOST=mongodb://<Database-Private-IP>:27017/posts
printenv DB_HOST
```
Replace `<Database-Private-IP>` with your database instance's private IP
![](images/node-export-db-host.png)

## Testing Your Setup

### 1. Test Database Connection
From your App Instance:
```bash
# Install MongoDB client
sudo apt-get install mongodb-clients

# Try connecting to your database
mongosh mongodb://<Database-Private-IP>:27017
```
You should see the MongoDB shell prompt

### 2. Test Web Application
1. Access your app through browser:
   ```
   http://<Your-App-Public-IP>
   ```
2. You should see your application page
3. Try accessing the posts page to verify database connection

## Troubleshooting Guide

### Can't Connect to MongoDB?
1. Check MongoDB is running:
   ```bash
   sudo systemctl status mongod
   ```
2. Verify bindIp in mongod.conf
3. Check security group allows port 27017
4. Verify DB_HOST environment variable

### Application Not Loading?
1. Check NGINX is running:
   ```bash
   sudo systemctl status nginx
   ```
2. Verify Node.js version:
   ```bash
   node -v
   ```
3. Check application logs:
   ```bash
   pm2 logs
   ```

### Security Group Issues?
1. Verify all required ports are open
2. Check source IPs/security groups
3. Remember:
   - App needs ports 22, 80, 3000
   - Database needs ports 22, 27017

## Security Best Practices

1. **Regularly Update Systems**
   ```bash
   sudo apt-get update && sudo apt-get upgrade -y
   ```

2. **Monitor Logs**
   ```bash
   sudo tail -f /var/log/nginx/error.log  # NGINX errors
   sudo tail -f /var/log/mongodb/mongod.log  # MongoDB logs
   ```

3. **Backup Database Regularly**
   ```bash
   mongodump --uri="mongodb://<Database-Private-IP>:27017"
   ```

4. **Keep Security Groups Tight**
   - Only open necessary ports
   - Restrict sources where possible
   - Review rules regularly

Remember: This setup is for learning purposes. Production environments need additional security measures!
