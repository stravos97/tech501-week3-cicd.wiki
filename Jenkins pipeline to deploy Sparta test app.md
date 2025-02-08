# Jenkins Pipeline Guide: Deploying the Sparta Test App

## Introduction
This guide will walk you through setting up a complete Continuous Integration/Continuous Deployment (CI/CD) pipeline using Jenkins. The pipeline consists of three jobs that work together to test, merge, and deploy your application.

### What is CI/CD?
- **Continuous Integration (CI)**: Automatically tests code changes when developers push updates
- **Continuous Deployment (CD)**: Automatically deploys successfully tested code to production
- **Benefits**: Faster development, fewer bugs, automated testing and deployment

### Why Three Jobs?
1. **Job 1 (Testing)**: Ensures your code changes work correctly
2. **Job 2 (Merging)**: Safely combines tested code with the main codebase
3. **Job 3 (Deployment)**: Gets your code running on the production server

## Quick Start Guide

### 1. Initial Setup (One-time)
1. Install required Jenkins plugins
2. Set up GitHub SSH keys
3. Configure AWS EC2 instance
4. Install dependencies on EC2

### 2. Create Pipeline (10-15 minutes)
1. Create Job 2 (CI Merge):
   ```
   Dashboard → New Item → Freestyle project
   Name: <yourname>-job2-ci-merge
   ```

2. Create Job 3 (CD Deploy):
   ```
   Dashboard → New Item → Freestyle project
   Name: <yourname>-job3-cd-deploy
   ```

### 3. Test Pipeline (5 minutes)
1. Create dev branch:
   ```bash
   git checkout -b dev
   ```

2. Make test change:
   ```bash
   echo "Test change" >> README.md
   git add README.md
   git commit -m "Test pipeline"
   git push origin dev
   ```

3. Watch pipeline execute:
   - Job 1: Tests code
   - Job 2: Merges to main
   - Job 3: Deploys to EC2

## Security Considerations

### 1. Access Control
- Use Jenkins Role-Based Access Control (RBAC)
- Limit admin access to necessary users
- Use separate service accounts for automation

### 2. Credential Management
- Store all credentials in Jenkins Credentials Manager
- Never hardcode sensitive data in scripts
- Rotate credentials regularly
- Use encrypted credentials only

### 3. Network Security
- Configure Jenkins behind a firewall
- Use HTTPS for web interface
- Limit incoming connections to necessary ports
- Keep security groups restrictive

### 4. Source Code Security
- Enable branch protection rules
- Require code reviews
- Run security scans in pipeline
- Keep dependencies updated

### 5. Deployment Security
- Use principle of least privilege
- Secure SSH connections
- Monitor deployment logs
- Regular security audits

## Prerequisites

### Required Components
- Jenkins server is installed and running
- Job 1 (`<yourname>-job1-ci-test`) is already set up and working
- Access to a GitHub repository
- An AWS EC2 instance ready for deployment

### Prerequisites Check
Before starting, verify you have everything ready:

1. **Jenkins Server**
   - Jenkins is running and accessible
   - You have admin access to Jenkins
   - Required plugins installed:
     - Git plugin
     - GitHub plugin
     - SSH plugin
     - Copy Artifact plugin

2. **GitHub Repository**
   - Repository contains your application code
   - You have admin access to the repository
   - SSH key pair is set up for GitHub

3. **AWS EC2 Instance**
   - Instance is running
   - You have the .pem key file
   - Security group allows:
     - SSH access (port 22) from Jenkins
     - Application port (e.g., 3000) for web access
   - Required software installed:
     - Node.js
     - npm
     - PM2 (for process management)

## Pipeline Overview

### Pipeline Flow Diagram
```mermaid
graph LR
    A[Developer Push] -->|to dev branch| B[Job 1: CI Test]
    B -->|Tests Pass| C[Job 2: CI Merge]
    B -->|Tests Fail| F[Fix Issues]
    F -->|New Push| B
    C -->|Merge Success| D[Job 3: CD Deploy]
    D -->|Deploy Success| E[Live on EC2]
```

### Pipeline Jobs
1. **Job 1 (CI Test)**
   - Triggered by: Push to dev branch
   - Purpose: Tests code changes
   - Output: Pass/Fail status

2. **Job 2 (CI Merge)**
   - Triggered by: Successful Job 1
   - Purpose: Merges dev into main
   - Output: Updated main branch

3. **Job 3 (CD Deploy)**
   - Triggered by: Successful Job 2
   - Purpose: Deploys to EC2
   - Output: Live application

## Step-by-Step Guide

### 1. Setting Up Job 2 (CI Merge)

#### Creating the Job
1. Go to Jenkins Dashboard
2. Click "New Item"
3. Enter name: `<yourname>-job2-ci-merge`
4. Select "Freestyle Project"
5. Click "OK"

#### General Settings
![General Configuration](images/IMG-061540.png)
- **Description**: A clear description helps team members understand the job's purpose
- **Discard old builds**: Enabled
  - What: Automatically removes old build records and artifacts
  - Why: Prevents Jenkins from running out of disk space
  - Setting: Keep only last 5 builds (recommended for most projects)
  - Benefit: Maintains server performance while keeping recent build history

#### Source Code Management
![Source Code Management](images/IMG-061609.png)
- Select "Git"
  - Why Git?: Industry standard version control system that tracks code changes

- **Repository URL**: Enter your GitHub repo URL (must end with .git)
  ```
  https://github.com/yourusername/repo-name.git
  ```
  - The .git extension tells Jenkins this is a Git repository
  - Format: https://github.com/[username]/[repository-name].git

- **Credentials**: Select your GitHub credentials
  - What: SSH key pair for secure communication between Jenkins and GitHub
  - Why: Allows Jenkins to access your repository without passwords
  - Setup:
    1. Private key goes in Jenkins (like a unique house key)
    2. Public key goes in GitHub (like telling GitHub which key to accept)
  - Important: When adding private key, include BOTH header and footer:
  ```
  -----BEGIN OPENSSH PRIVATE KEY-----
  [key content]
  -----END OPENSSH PRIVATE KEY-----
  ```
  - Common Error: Missing headers/footers will cause authentication failures

#### Branch Configuration
![Branch Settings](images/IMG-071138.png)
Under Source Code Management > Additional Behaviors:
1. Click "Add" > "Merge before build"
   - Why: Ensures code changes are compatible with main branch before building

2. Configure merge settings:
   - **Name of repository**: `origin`
     - What: The default name for your GitHub repository
     - Why: Tells Jenkins where to find your code
   
   - **Branch to merge to**: `main`
     - What: Your production-ready code branch
     - Why: This is where tested code will end up
   
   - **Merge strategy**: Default
     - What: How Git combines code changes
     - Why: Works well for most situations
   
   - **Fast-forward mode**: FF only
     - What: Ensures clean, linear history
     - Why: Prevents complicated merge scenarios

#### Post-Build Actions
![Post Build Configuration](images/IMG-071136.png)

##### Git Publisher Configuration
1. Add "Git Publisher"
   - What: Handles Git operations after build
   - Why: Ensures code changes are properly saved

2. Enable Important Options:
   - ✅ **Push Only If Build Succeeds**
     - What: Only pushes code if all tests pass
     - Why: Prevents broken code from reaching production
   
   - ✅ **Merge Results**
     - What: Saves the results of merging dev into main
     - Why: Keeps main branch updated with tested changes

3. Configure Push Settings:
   - **Branch to push**: `main`
     - What: The target branch for deployment
     - Why: Main branch represents production code
   
   - **Target remote name**: `origin`
     - What: Your GitHub repository
     - Why: Tells Jenkins where to push changes

##### Additional Post-Build Steps
4. Archive Build Artifacts
   - What: Saves important files from the build
   - Why: Makes files available for Job 3 deployment
   ```
   build/**/*
   package.json
   package-lock.json
   ```

5. Build Other Projects (Optional)
   - What: Triggers Job 3 automatically
   - Why: Creates continuous deployment pipeline
   - Setting: `<yourname>-job3-cd-deploy`

### 2. Setting Up Job 3 (CD Deploy)

#### Creating the Job
1. Create new Freestyle Project named `<yourname>-job3-cd-deploy`
2. Configure source code management same as Job 2

#### Build Triggers
![Build Triggers](images/IMG-071214.png)
- Select "Build after other projects are built"
  - What: Automatically starts this job when another job finishes
  - Why: Creates an automated pipeline where jobs run in sequence

- Project to watch: `<yourname>-job2-ci-merge`
  - What: The previous job in your pipeline
  - Why: Ensures proper order: Test → Merge → Deploy

- Trigger only if build is stable
  - What: Only runs if previous job succeeded
  - Why: Prevents deploying broken code

#### Artifact Management
1. Install "Copy Artifact Plugin" if not already installed
   - What: A Jenkins plugin for sharing files between jobs
   - Why: Needed to move your built code to the deployment job

2. Add build step: "Copy artifacts from another project"
   - Project name: `<yourname>-job2-ci-merge`
     - What: The job containing your tested code
     - Why: Gets the code ready for deployment

   - Which build: Latest successful build
     - What: The most recent working version
     - Why: Ensures you deploy working code

   - Artifacts to copy: `build/**`
     - What: All files in the build directory
     - Why: Includes everything needed to run your application
     - The /** means "include all files and subdirectories"

#### AWS EC2 Deployment Configuration
![AWS Configuration](images/IMG-071753.png)

##### Setting Up SSH Access
1. Add SSH credentials for EC2:
   - Navigate to: Manage Jenkins > Manage Credentials
   - Click: Add Credentials > SSH Username with private key
   - Fill in the details:
     - **Username**: `ubuntu` (or your EC2 username)
       - What: The default user for Ubuntu EC2 instances
       - Why: Needed to log into your server
     
     - **Private key**: Your .pem file content
       - What: The private key file from AWS
       - Why: Allows secure access to your EC2 instance
       - How: Copy entire content including:
         ```
         -----BEGIN RSA PRIVATE KEY-----
         [key content]
         -----END RSA PRIVATE KEY-----
         ```

##### Deployment Commands
2. Add build step: "Execute shell"
   ```bash
   # Deploy to EC2 instance
   ssh ubuntu@your-ec2-ip '
     # Navigate to app directory
     cd /app
     
     # Stop existing application (if running)
     pm2 stop app || true
     
     # Install dependencies
     npm install
     
     # Start application using PM2
     pm2 start app.js
   '
   ```
   
   Command Breakdown:
   - `cd /app`: Changes to application directory
   - `pm2 stop app`: Stops any running instance
   - `npm install`: Updates dependencies
   - `pm2 start`: Launches application in background

   Note: Replace `your-ec2-ip` with your actual EC2 instance IP address

## Testing the Pipeline

### Understanding the Test Process
The pipeline follows a specific flow to ensure safe and tested deployments:

1. Create a dev branch locally:
   ```bash
   git checkout -b dev
   ```
   - What: Creates a new branch for your changes
   - Why: Keeps experimental code separate from production

2. Make changes in dev branch
   - What: Write your new code or fix bugs
   - Why: Isolates changes until they're tested

3. Push changes to GitHub
   - What: Uploads your code to GitHub
   - Why: Triggers the Jenkins pipeline

4. Watch the Pipeline:
   - Job 1 runs tests
     - What: Checks if your code works
     - Why: Catches problems early
   
   - Job 2 merges to main if tests pass
     - What: Combines your changes with production code
     - Why: Keeps main branch stable
   
   - Job 3 deploys to EC2
     - What: Updates your live application
     - Why: Makes changes available to users

## Troubleshooting

### Common Issues and Solutions

1. **SSH Key Errors**
   - **Symptoms**:
     - "Permission denied (publickey)"
     - "Authentication failed"
   
   - **Solutions**:
     - Verify private key format:
       ```
       -----BEGIN RSA PRIVATE KEY-----
       [key content]
       -----END RSA PRIVATE KEY-----
       ```
     - Check key permissions on Jenkins:
       - Should be readable only by Jenkins
       - Try: `chmod 400 your-key.pem`
     - Confirm public key is in EC2's authorized_keys

2. **Merge Conflicts**
   - **Symptoms**:
     - "Automatic merge failed"
     - "Merge conflict in [file]"
   
   - **Solutions**:
     1. Pull latest main branch locally
     2. Merge main into your dev branch
     3. Resolve conflicts in your code editor
     4. Test changes locally
     5. Push updated dev branch

3. **Deployment Failures**
   - **Symptoms**:
     - "Connection refused"
     - "npm: command not found"
     - Application not starting
   
   - **Solutions**:
     1. EC2 Instance Checks:
        - Verify instance is running
        - Check security group allows Jenkins IP
        - Confirm port 22 (SSH) is open
     
     2. Dependencies Check:
        - Node.js installed: `node --version`
        - NPM installed: `npm --version`
        - PM2 installed: `pm2 --version`
     
     3. Application Check:
        - Correct directory structure
        - All environment variables set
        - Proper file permissions

4. **Build Artifact Issues**
   - **Symptoms**:
     - "No artifacts found"
     - Empty build directory
   
   - **Solutions**:
     - Verify Job 2 is archiving artifacts
     - Check artifact path matches exactly
     - Ensure successful Job 2 build exists

## Glossary of Terms

### Jenkins Terms
- **Job/Project**: A configured task that Jenkins executes
- **Build**: Single execution of a job
- **Workspace**: Directory where Jenkins builds your code
- **Artifact**: Files generated during a build
- **Pipeline**: Series of connected jobs
- **Freestyle Project**: Basic job type in Jenkins
- **Build Trigger**: Event that starts a job
- **Post-build Action**: Task executed after build completion

### Git Terms
- **Branch**: Independent line of development
- **Merge**: Combining changes from different branches
- **Origin**: Default name for remote repository
- **Main/Master**: Primary branch of repository
- **Dev**: Development branch for testing changes
- **Push**: Upload local changes to remote repository
- **Pull**: Download changes from remote repository

### Deployment Terms
- **SSH**: Secure Shell protocol for remote access
- **EC2**: Amazon's virtual server service
- **PM2**: Process manager for Node.js applications
- **Security Group**: AWS firewall rules
- **.pem file**: Private key file for SSH access
- **Port**: Network endpoint (e.g., 22 for SSH)
- **Environment Variable**: Configuration setting

## Common Errors and Solutions

### 1. Jenkins Build Failures
```
ERROR: Build step failed with exception
```
- **Cause**: Build script error or missing dependency
- **Solution**: 
  1. Check build logs for specific error
  2. Verify all required tools are installed
  3. Test build commands locally first

### 2. Git Authentication
```
ERROR: Permission denied (publickey)
```
- **Cause**: SSH key not properly configured
- **Solution**:
  1. Verify key format in Jenkins
  2. Check key permissions
  3. Test SSH connection manually:
     ```bash
     ssh -T git@github.com
     ```

### 3. Deployment Connection
```
ERROR: Connection refused to EC2
```
- **Cause**: Network/firewall issues
- **Solution**:
  1. Check EC2 security group:
     - Port 22 open for Jenkins IP
  2. Verify EC2 is running
  3. Test connection:
     ```bash
     ssh -i key.pem ubuntu@ec2-ip
     ```

### 4. Node.js Application
```
ERROR: npm not found
```
- **Cause**: Node.js not installed or wrong version
- **Solution**:
  1. Install Node.js:
     ```bash
     curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
     sudo apt-get install -y nodejs
     ```
  2. Verify installation:
     ```bash
     node --version
     npm --version
     ```

## Best Practices

### Development Practices
1. **Branch Management**
   - Always work in dev branch first
   - Keep branches up to date with main
   - Delete old branches after merging

2. **Code Changes**
   - Keep commits small and focused
   - Write clear commit messages
   - Test changes locally before pushing

### Jenkins Best Practices
1. **Build Management**
   - Monitor build logs regularly
   - Set up build notifications
   - Keep builds fast (under 10 minutes)
   - Clean up old builds automatically

2. **Security**
   - Regularly rotate SSH keys
   - Use credentials management
   - Limit access permissions
   - Keep Jenkins updated

3. **Documentation**
   - Document custom configurations
   - Keep pipeline documentation updated
   - Include troubleshooting steps
   - Document environment requirements

### Deployment Practices
1. **Version Control**
   - Tag successful deployments
   - Keep deployment scripts in repo
   - Version your application

2. **Monitoring**
   - Monitor deployment success
   - Check application logs
   - Set up alerts for failures
   - Monitor EC2 resource usage

3. **Backup and Recovery**
   - Keep backup of configuration
   - Document rollback procedures
   - Test recovery processes
