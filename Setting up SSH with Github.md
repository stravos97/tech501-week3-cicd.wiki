### 1. Generate an SSH Key

Run the following command to generate a new RSA key (4096 bits) with your email as a comment:
![Pasted image 20250204154321](


```bash
ssh-keygen -t rsa -b 4096 -C "haashimalvi@pm.me"
```
- **Tip:**  
    Name your SSH key something that relates to the service (for example, `gh-hetzner-vm`) and store it in your `~/.ssh`directory.
    

![Pasted image 20250204154459](https://github.com/user-attachments/assets/8bcc0e92-cb1a-45be-a044-d1c25d12587c)

- **Verify Key Location:**  
    Make sure the key file is in the correct directory. You can check your public key with:
    
```bash
    cat ~/.ssh/gh-hetzner-vm.pub
```
    
- **Copy the Public Key:**  
    Copy the output (your public key) to your clipboard.

![Pasted image 20250204154552](https://github.com/user-attachments/assets/a8e11431-4c80-48b5-918a-5290c1b4f376)

### 2. Add Your SSH Key to GitHub

1. **Log In and Navigate:**
    
    - Log in to [GitHub](https://github.com/).
    - Go to **Settings** (click on your profile picture in the top right, then **Settings**).
2. **Add SSH Key:**
    
    - In the left sidebar, click on **SSH and GPG Keys**.
    - Click **New SSH key** (or **Add SSH key**).
    - Paste your public key into the key field and give it a descriptive title (e.g., "GH Hetzner VM Key").
    - Click **Add SSH key**.


![Pasted image 20250204154954](https://github.com/user-attachments/assets/44bb889f-75a0-4f1a-9038-c5020a0f50ea)

Navigate to `SSH and GPG Keys`

![Pasted image 20250204155033](https://github.com/user-attachments/assets/a6d93ebf-7d7b-4197-ade9-3a85b47c6e9f)


Click `Create` and insert your public key with a name that best describes the device it is coming from.

Click `Add SSH Key`

![Pasted image 20250204155205](https://github.com/user-attachments/assets/e4c462c6-2eba-4e3c-a92e-308b9b38d0f3)

### 3. Start the SSH Agent & Add Your Key

- **Start the SSH Agent:**
    
    
```bash
     eval `ssh-agent -s`
```
    
  **What does this do?**  
    It starts the SSH agent in the background, which manages your SSH keys for authentication.
    
- **Add Your Private Key to the Agent:**
    
```bash
    ssh-add ~/.ssh/gh-hetzner-vm
```
    
- **Verify SSH Connection to GitHub:**
    

```bash
    
    ssh -T git@github.com
```
    
    If successful, you should see a welcome message from GitHub confirming that your SSH key is set up correctly.
    
![Pasted image 20250204155336](https://github.com/user-attachments/assets/8e161682-5102-41a2-a42d-6f3bf2d4d5c0)

![Pasted image 20250204160046](https://github.com/user-attachments/assets/24e9a63a-f9f4-4d66-9877-56388b5a9089)


![Pasted image 20250204160135](https://github.com/user-attachments/assets/4ba97f47-f769-42a9-8a63-3bd6077820c6)

### 4. Creating and Testing a Git Repository

1. **Initialize a Local Repository:**
    
    Create a new directory (for example, `tech501-test-ssh`) and initialize a Git repository:
    
![Pasted image 20250204160430](https://github.com/user-attachments/assets/dedb8645-4aba-43cd-93a7-b776e2fd7a10)

```bash
mkdir tech501-test-ssh
cd tech501-test-ssh
git init
```

**Create a Repository on GitHub Using GitHub CLI:**

Use the GitHub CLI (if installed) to create the repo: on Github. For that I am using **Github CLI** which uses the `gh` command.
```bash
gh repo create tech501-test-ssh --public --source=. --remote=origin
```

Alternatively, create the repository manually on the GitHub web portal.

![Pasted image 20250204160941](https://github.com/user-attachments/assets/61646525-7a91-4259-8c21-bfb2061dbcda)

**Follow GitHub’s Post-Init Instructions:**

Once created we need to run the following list of commands. This changes from repo to repo on first init. Github **will** always give you these instructions on a new repo creation so we can copy and paste.

![Pasted image 20250204161152](https://github.com/user-attachments/assets/388f412a-b21c-4a0f-b396-bdf3ae1b6410)
```bash
echo "# tech501-test-ssh" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:stravos97/tech501-test-ssh.git
git push -u origin main
```

![Pasted image 20250204161246](https://github.com/user-attachments/assets/dbf09823-dec2-4003-96c8-cb10c53708f0)

**Set Git User Configuration:**

If Git complains that it doesn’t know who you are, set your user name and email:
```bash
git config --global user.email "haashimalvi@pm.me"
git config --global user.name "Haashim"
```
Now, your commits will be correctly attributed.

![Pasted image 20250204161457](https://github.com/user-attachments/assets/f4c4c550-fdd3-4219-82d9-0dc0a8f862d1)

If we go back to Github we can see this was set successfully

![Pasted image 20250204161539](https://github.com/user-attachments/assets/7a7aba77-93db-48e1-96ce-5061b48077d1)
We need to add read/write access to a single repo, for our test ci/cd repo

our key might be bad, bcause it is just linked to my laptop. I generated a new one just for this. Going add the private key to jenkins and public key to github

![](images/IMG-061355.png)

![](images/IMG-061404.png)
![](images/IMG-061405-1.png)
![](images/IMG-061408.png)
Make sure you add /

```bash
https://github.com/stravos97/tech501-sparta-app-cicd/
```

![](images/IMG-061410.png)

We need our private ssh key

![](images/IMG-061411.png)

![](images/IMG-061413.png)

This one doesn't have the name in it, remove it later and add it with my name in it

![](images/IMG-061425.png)

![](images/IMG-061432.png)

latest image, this is the correct settings

![](images/IMG-061435.png)
![](images/IMG-061436.png)

based on structure from root folder
![](images/IMG-061437.png)

![](images/IMG-061437-1.png)
