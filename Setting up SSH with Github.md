![Pasted image 20250204154321](Pasted%20image%2020250204154321.png)

```bash
ssh-keygen -t rsa -b 4096 -C "haashimalvi@pm.me"
```
Name your ssh something that relates to the service you are using and put it in `.ssh` dir
![Pasted image 20250204154459](Pasted%20image%2020250204154459.png)
Make sure it is moved to the right dir

![Pasted image 20250204154552](Pasted%20image%2020250204154552.png)
Run cat in you ssh dir. If you are in your home dir, then you can run:
```bash
cat ~/.ssh/gh-hetzner-vm.pub
```
Copy your public key to your clipboard

Navigate to github.com and login. Then go to your settings:
![Pasted image 20250204154954](Pasted%20image%2020250204154954.png)
Navigate to `SSH and GPG Keys`
![Pasted image 20250204155033](Pasted%20image%2020250204155033.png)

Click `Create` and insert your public key with a name that best describes the device it is coming from.
Click `Add SSH Key`
![Pasted image 20250204155205](Pasted%20image%2020250204155205.png)

You then need to start your ssh key agent
What does this do?
![Pasted image 20250204155336](Pasted%20image%2020250204155336.png)
```bash
eval `ssh-agent -s`
```

After starting the agent we can then add the private key to this agent
![Pasted image 20250204160046](Pasted%20image%2020250204160046.png)
```bash
ssh-add ~/.ssh/gh-hetzner-vm
```


You can check if your ssh key is working properly by running

```bash
ssh -T git@github.com
```
If successful, we should see:
![Pasted image 20250204160135](Pasted%20image%2020250204160135.png)

We then need to make a repo and test it with ssh authentication
![Pasted image 20250204160430](Pasted%20image%2020250204160430.png)
We ran `git init` in the newly created dir `tech501-test-ssh`

The git repo needs to be created on Github. For that I am using **Github CLI** which uses the `gh` command.
```bash
gh repo create tech501-test-ssh --public --source=. --remote=origin
```
This can also be done manually on the web portal:
![Pasted image 20250204160941](Pasted%20image%2020250204160941.png)
Once created we need to run the following list of commands. This changes from repo to repo on first init. Github **will** always give you these instructions on a new repo creation so we can copy and paste.
![Pasted image 20250204161152](Pasted%20image%2020250204161152.png)
```bash
echo "# tech501-test-ssh" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:stravos97/tech501-test-ssh.git
git push -u origin main
```
![Pasted image 20250204161246](Pasted%20image%2020250204161246.png)
This didn't work in this case because on first initialization git doesn't know who you are. This can be set with the following commands:
```bash
git config --global user.email "haashimalvi@pm.me"
git config --global user.name "Haashim"
```
Once set, we should be successful
![Pasted image 20250204161457](Pasted%20image%2020250204161457.png)
If we go back to Github we can see this was set successfully
![Pasted image 20250204161539](Pasted%20image%2020250204161539.png)