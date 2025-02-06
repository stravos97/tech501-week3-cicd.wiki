![](images/aws-ssh-key-selection.png)
Use your current ssh key from your pc

Use Ireland for your region

### 1. Launching an AWS EC2 Instance

1. **Select an AMI and Instance Type:**
    
    - Use Ubuntu 22.04 (or your preferred Ubuntu version).
    - Choose a **t3.micro** instance.
    - Note the instance username (typically `ubuntu`).
2. **Configure Security Group:**
    
    - Allow **SSH** (for testing purposes; disable later for production).
    - Allow **HTTP** traffic.
3. **Launch the Instance:**
    
    - Click **Launch instance**.
    - Note the instance's Public IP address.
4. **SSH Into the Instance:**
    
```bash
    ssh ubuntu@<Public_IP_Address>
```
    
    Replace `<Public_IP_Address>` with your instance’s IP.

![](images/aws-ec2-t3micro-ubuntu.png)

Take a note of the instance username e.g. `ubuntu`

![](images/aws-ec2-allow-ssh-http.png)

and allow SSH and HTTP traffic. SSH for testing , it will be disabled later

Click `Launch instance` and then find the public IP address

![](images/aws-ssh-connection.png)


So we can ssh into it. In this case:
```bash
ssh ubuntu@63.33.65.145
```
Note the username of the instance is set when we createed the VM


Once we have SSH'd in we are following the same steps as before, namely:

1. Update the system
2. Install and configure Mongodb

**Update the System:**
```bsah
sudo apt-get update && sudo apt-get upgrade -y
```

**Install Mongo DB**

[Setup instructions](https://www.mongodb.com/docs/v7.0/tutorial/install-mongodb-on-ubuntu/)

![](images/mongo-installation.png)

**Configure MongoDB**

- Edit the MongoDB configuration file (commonly `/etc/mongod.conf`).
- Set the `bindIp` to allow connections from your internal network (for example, update to include your VM’s VNet IP).

![](images/mongo-bindip-config.png)

![](images/mongo-config-changes.png)


**Enable and Restart MongoDB:**

```bash
sudo systemctl enable mongod 
sudo systemctl restart mongod 
sudo systemctl status mongod
```

> **Explanation:**

- `enable mongod`: Ensures MongoDB starts on boot.
- `restart mongod`: Applies configuration changes.
- `status mongod`: Verifies MongoDB is running.

![](images/aws-security-group-mongodb.png)

**Configure Security Group for MongoDB:**

- Allow access to the MongoDB port (usually 27017) so your application can connect using the VNet IP.
### Deploying the Application
#### A. SSH Into the Application Instance

For the application tier, use SSH (for example):

![](images/aws-sparta-deploy-step1.png)

![](images/aws-sparta-deploy-step2.png)
Enable port 3000
![](images/aws-enable-port3000.png)

![](images/aws-ssh-into-instance2.png)

We are then SSH'ing into the new one:

```bash
ssh ubuntu@34.253.228.178
```
Once logged in, update the system again

Then follow the process of

4. Install NGINX
5. Install node
6. Setup the reverse proxy

#### B. Update and Install Dependencies

1. **Update the System:**

```bash
sudo apt-get update && sudo apt-get upgrade -y
```

2. **Install NGINX:**
    
    - NGINX will serve as a web server and reverse proxy.
        
        `sudo apt-get install nginx -y` 
        `sudo systemctl status nginx`
        
        - **Explanation:**
            - `apt-get install nginx`: Installs the NGINX web server.
            - `systemctl status nginx`: Checks the status of the NGINX service to ensure it's running.
            - NGINX will serve as a web server and reverse proxy.

![](images/nginx-installation.png)

**Configure NGINX Reverse Proxy:**

Edit the default site configuration:

```bash
sudo vi /etc/nginx/sites-available/default
```

![](images/Pasted%20image%2020250205150043.png)

Edit this file
```bash
sudo vi /etc/nginx/sites-available/default
```

and set:
```bash
location / 
{ proxy_pass http://localhost:3000; }
```

Then, restart NGINX:

```bash
sudo systemctl restart nginx
```


**Install Node & NPM**

1. **Install NPM and Node.js (Using Nodesource):**
    
```bash
sudo DEBIAN_FRONTEND=noninteractive bash -c "curl -fsSL https://deb.nodesource.com/setup_20.x | bash -"
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y nodejs
sudo apt-get install npm
```
	
1. Verify Installations:   

```bash
npm -y 
node -v 
npm -v
```

I'm currently using npm -v `8.5.1`, and node -v `v12.22.9`

If you get this error:

![](images/node-wrong-version-error.png)

**Note:**  

If you encounter a version error, you may need to uninstall and reinstall Node.js using the correct version.

![](images/node-export-db-host.png)
####   D. Configure the Application Environment

1. **Export the MongoDB Host Variable:**
You then need to export the DB host as an environmental variable for the sparta app to query the DB

```bash
export DB_HOST=mongodb://172.31.48.7:27017/posts
printenv DB_HOST
```

**Explanation:**  
This sets the environment variable for your application to connect to the MongoDB instance. Ensure the printed value is correct.

#### Deploy and Test the Application:

Follow your usual process (e.g., cloning your repository, installing dependencies, and starting your application).

_Once deployed, access the DB page to verify connectivity._