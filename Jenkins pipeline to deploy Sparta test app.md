##  Task
```
Pre-requisites: You already have: 

- Job 1 <yourname>-job1-ci-test working 

_Steps:_ 

1. Get Job 2 working: 

- Name Job 2: similar to <yourname>-job2-ci-merge 
- Create a _dev_ branch on your local git repo sparta-test-app-cicd 
- Make a change to _dev_ branch and push the code to GitHub - the webhook needs to trigger the pipeline 
- If the tests pass on Job 1, Job 2 should run (and the code should merge from _dev_ to _main_ branch) 

2. Get Job 3 working: 

- Name Job 3: similar to <yourname>-job3-cd-deploy 
- Copy the updated & tested code **from Jenkins** to the AWS EC2 instance 
- Jenkins will need to SSH into the EC2 instance to update the code & re-run the app 
- Each person will need to add the key/SSH credentials/pem file on Jenkins for Job 3 to access your EC2 instance (unless everyone is using the same key pair for their EC2 instances - in this case only one person needs to add the private key on Jenkins) 
- To copy the code from Jenkins to to EC2, use the scp or rsync commands from Jenkins 

- DO NOT: git clone from _main_ branch and push to production 

- You will need an EC2 instance already running 

- Should use normal image you need to run the app. Examples: 

- For the Sparta test app using Node JS 20, you will need Ubuntu 22.04 LTS 
- For the Sparta test app using Node JS 12, you will need Ubuntu 18.04 LTS 
- For the Java 17 "World" API, you will need Ubuntu 22.04 LTS 

- Use normal SG rules, but allow Jenkin's IP to SSH in 
- Must have all dependencies installed to run your app 

3. Document with: 

- important screenshots (especially homepage updated via CICD pipeline) 
- diagram to explain your CICD pipeline 
- paste link to documentation around COB
```

![](images/IMG-061132.png)

## Task 2

Make sure Job 1 is linked to /dev 
Make Job 1 have a post script to link to job2

![](images/IMG-061614.png)
We also made a new branch called dev, which we will test our changes out on

![](images/IMG-061615.png)

We also pushed a change to this branch which we will test to see if it is merged onto main with Jenkisn job 2

![](images/IMG-061609-1.png)

![](images/IMG-061535-1.png)

First we made a job called `haashim-job2-ci-merge`

We set it up with the default settings
![](images/IMG-061540.png)
Where only 5 builds are retained

![](images/IMG-061542.png)
![](images/IMG-061557.png)

The repository URL needs to end in .git and we need to user the credentials e have already generated. These are the ones we have linked to our Github repo. This is where the private key is on Jenkins and the public key is on Github

```
https://github.com/stravos97/tech501-sparta-app-cicd.git
```

![](images/IMG-061609.png)


We then made a new b

![](images/IMG-061638.png)

I have currently been stuck on this error which I can't fix. I have check my public and private key, remade them and check if they have been put in the right place but I'm still getting an error 

![](images/IMG-061711.png)

The solution to this error is that when you are copying the private key, you have to include 

```
-----BEGIN OPENSSH PRIVATE KEY-----
-----END OPENSSH PRIVATE KEY-----
```
the entire contents of the file including  the hyphens 

look up how to do a git merge with a jenkins plugin
need to make sure my document is good on how to create a dev branch

![](images/IMG-071057.png)

this is the shortcut way, which switches into the branch too
![](images/IMG-071058.png)

![](images/IMG-071059.png)
edit this file to show the changes in our home page for ci/cd,

once this change has been shown on the website, link this in the group chat, do twice, this has to happen in the dev branch

git publisher plugin

![](images/IMG-071136.png)

![](images/IMG-071138.png)

### ✅ **Step 1: Configure Git Publisher to Push Correctly**

1. **In your job configuration**, scroll to **Post-build Actions** > **Git Publisher**.
2. Make sure the following options are set:
    - ✅ **Push Only If Build Succeeds**
    - ✅ **Merge Results**
3. **Branches to Push**:
    - Click **Add Branch**, and enter:
        - **Branch to push:** `main`
        - **Target remote name:** `origin`

This will ensure the `main` branch gets updated with the result of the merge.

---

### ✅ **Step 2: Pre-Build Merge Configuration**

4. Scroll up to **Source Code Management** > **Git**.
5. Click **Add** under **Additional Behaviours**.
6. Select **Merge before build**, and configure:
    - **Name of repository:** `origin`
    - **Branch to merge to:** `main`
    - **Merge strategy:** Default (or recursive)
    - **Fast-forward mode:** Choose **FF only** (matches `--ff-only` behavior you mentioned).

---

### 📝 **How It Works**

- The job will **fetch and checkout** the `dev` branch.
- It will attempt to **merge `dev` into `main` before the build**.
- If successful, after the build, Jenkins will **push `main` (with merged changes) back to the origin.**

---

### 💡 Final Settings Recap:

|Setting|Value|
|---|---|
|Source Code Repository|`origin`|
|Branch Specifier|`*/dev`|
|Merge before build|`origin` → `main`|
|Branch to push (Git Publisher)|`main` → `origin`|
|Fast-forward only|Enabled|

This is the correct way to **merge `dev` into `main` and push the merged result to `main`.** Let me know if anything isn’t clear! 🚀


### What You Want:

✅ Push `dev` to `main`.

This is essentially a merge workflow where `dev` is merged into `main`, and then `main` is updated in the repository.

---

### Updated Steps to Configure Correctly:

1. **Source Code Management Setup:**
    
    - Under **Source Code Management**, ensure:
        - **Repository URL**: Your Git repository.
        - **Credentials**: The private SSH key you are using.
2. **Merge Before Build:**
    
    - Click **Add Additional Behaviours** under Source Code Management.
    - Select **Merge before build** and configure:
        - **Name of repository**: `origin`
        - **Branch to merge to**: `main`
        - **Merge strategy**: Recursive (default is fine)
        - **Fast-forward mode**: Choose `FF only` (for `--ff-only` behavior)
3. **Post-Build Actions:**
    
    - In **Post-build Actions**, select **Git Publisher**.
    - Enable:
        - **Push Only If Build Succeeds** ✅
        - **Merge Results** ✅
    - Under **Branches:**
        - Click **Add Branch**.
        - **Branch to push**: `main`
        - **Target remote name**: `origin`

This ensures Jenkins merges `dev` into `main` and then pushes `main`.

---

### Explanation of Behavior:

4. Jenkins will fetch all branches.
5. Jenkins will checkout the `main` branch.
6. Jenkins will merge the `dev` branch into `main`.
7. If the build succeeds, Jenkins will push the updated `main` branch back to `origin`.

---

### Alternative (Force Push `dev` to `main`):

If you want to directly **replace `main` with `dev` (force push)**, you can:

8. Under **Post-build Actions**, select **Force Push** in **Git Publisher**.
9. Add a branch as:
    - **Branch to push**: `dev`
    - **Target remote name**: `origin`
    - **Target branch name**: `main`

However, this is a destructive action that overwrites history and should be avoided unless absolutely necessary.

### **🚀 Jenkins Workflow Breakdown**

| Step  | Action                                       | What Happens Internally?                                                                             |
| ----- | -------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **1** | **Jenkins fetches the latest code**          | Runs `git fetch --all` to get the latest changes from `origin`.                                      |
| **2** | **Checks out the dev branch**                | Jenkins switches to `dev` (`git checkout dev`).                                                      |
| **3** | **Merges dev into main**                     | Jenkins performs `git merge --ff-only origin/dev` to merge `dev` into `main` on the local workspace. |
| **4** | **Build and test execution (if configured)** | Jenkins runs any defined build steps (compilation, tests, linting, etc.).                            |
| **5** | **Pushes the merged changes to main**        | If successful, Jenkins runs `git push origin main`, updating `main` on the remote repository.        |
The file was successfully added to main

![](images/IMG-071152.png)

We are now creating job 3

## **Step 1: Create the Jenkins Job**

1. Go to **Jenkins Dashboard**.
2. Click **New Item**.
3. Choose **Freestyle Project**.
4. Name the job **`<yourname>-job3-cd-deploy`**.
5. Click **OK** to create the job.



![](images/IMG-071156.png)

Configure job 3 in the same way as job 1

![](images/IMG-071200.png)


## **Step 1: Modify Job 2 (`haashim-job2-ci-merge`) to Archive the Build Artifacts**

1. **Go to Jenkins Dashboard** → Open **`haashim-job2-ci-merge`**.
    
2. Click **Configure**.
    
3. Scroll to **Post-build Actions**.
    
4. Click **Add post-build action** → Select **Archive the artifacts**.
    
5. In **Files to archive**, enter:
    
    CopyEdit
    
    `build/**`
    
    - Replace `build/**` with the correct directory where Jenkins generates the tested code.
    - If using a JAR or specific build file, use something like `target/*.jar`.
6. **Save** the changes.

![](images/IMG-071214.png)


### **✅ Recommended Settings for Archiving Artifacts**

Here’s what you should select:

1. **Files to Archive:** ✅ `build/**`
    
    - This ensures **everything inside the `build/` folder** is archived.
2. **Options to Enable:**
    
    - ✅ **Archive artifacts only if build is successful**
        - Prevents Jenkins from archiving broken builds.
    - ✅ **Fingerprint all archived artifacts** (Optional)
        - Helps track builds across different stages.
    - ✅ **Use default excludes**
        - This prevents unnecessary system files (like `.git`) from being archived.
    - ✅ **Treat include and exclude patterns as case-sensitive**
        - Keeps file matching strict, which is safer.
3. **Options You Can Ignore:**
    
    - ❌ **Do not fail build if archiving returns nothing**
        - Leave unchecked. If there's nothing to archive, you likely want to fix that.
    - ❌ **Follow symbolic links**
        - Not necessary unless your app relies on symlinks.

## **Step 2: Modify Job 3 (`haashim-job3-cd-deploy`) to Copy Artifacts from Job 2**

1. Open **`haashim-job3-cd-deploy`**.
    
2. Click **Configure**.
    
3. Scroll to **Build Triggers** and **ensure it's triggered by Job 2**:
    
    - **Check** "Build after other projects are built".
    - Enter the name of the previous job (`haashim-job2-ci-merge`).
    - Select **Trigger only if build is stable**.
4. Scroll to **Build Steps**.
    
5. Click **Add build step** → **Copy artifacts from another project**.
    
6. In **Project Name**, enter:
    
    sql
    
    CopyEdit
    
    `haashim-job2-ci-merge`
    
7. In **Which Build**, select:
    
    - `Latest successful build` (ensures you get the latest tested version).
8. In **Artifacts to copy**, enter:
    
    CopyEdit
    
    `build/**`
    
    - Again, adjust this based on your actual file structure.
9. **Save** the changes.

![](images/IMG-071217.png)

## **📌 Step 1: Install the "Copy Artifact Plugin"**

1. **Go to Jenkins Dashboard**.
2. Click **Manage Jenkins** → **Manage Plugins**.
3. Go to the **Available Plugins** tab.
4. **Search for** `Copy Artifact Plugin`.
5. **Install the plugin**, then restart Jenkins.

---

## **📌 Step 2: Add the Copy Artifacts Step in Job 3**

6. Open **Job 3 (`haashim-job3-cd-deploy`)** → **Configure**.
7. Scroll to **Build Steps** → Click **Add build step**.
8. Look for **"Copy artifacts from another project"** (this should now be available).
9. Configure it as follows:
    - **Project Name:** `haashim-job2-ci-merge`
    - **Artifacts to copy:** `build/**`
    - **Which Build:** `Latest successful build`


![](images/IMG-071314.png)



## **Step 2: Configure SSH Access to AWS EC2**

Jenkins needs SSH access to your **AWS EC2 instance** to deploy the app.

### **1. Add SSH Credentials in Jenkins**

10. **Go to Jenkins** > **Manage Jenkins** > **Manage Credentials**.
11. Under **Global Credentials**, click **Add Credentials**.
12. Choose **SSH Username with Private Key**.
13. **Enter the following details**:
    - **Username**: `ubuntu` (or the appropriate EC2 user)
    - **Private Key**: Select **Enter Directly**, then paste your `.pem` file content.
    - **ID**: Give it a unique name like `aws-ec2-ssh-key`.



1️⃣ **🚨 Deployment Step to AWS EC2 (Must be added in Build Steps)**

- You have copied the artifacts into Jenkins' workspace (`app`), but you need to **copy them to AWS EC2**.

**Solution:**

- Go to **Build Steps** → Click **Add build step** → **Execute Shell**
- Add the following script to copy and restart the app:


Jenkins **already starts `ssh-agent`** and loads the key **before the script runs**, so you **don’t need to manually start it** inside the script.

![](images/IMG-071753.png)