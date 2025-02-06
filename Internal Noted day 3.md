

### Our Jenkins Architecture

Git is a distrubuted VCS and you only get the true benifit once you push the changes to a remote repo

![](images/IMG-061100.png)

Jenkins is made up of master nodes. they should only be responsible of organsing and managing the pipelines. if they were responsible for user jobs, it is dangerous because if they crash the master node would also take out the whole server


![](images/IMG-061100-1.png)

The master node uses agent nodes to run the jobs

![](images/IMG-061100-2.png)

Job 1 is always responsible for testing the code 

A dev typically pushes to the dev branchand the feature needs to be tested in that branch

this leads to job 2 if job 1 is correct

Job 2 is responsible for merging dev branc into main 

If job 2 is successful then the code should be deploeyd to the vm in this case an EC@ instance

![](images/IMG-061100-3.png)

SSH credentials will b eneeded to merge code

![](images/IMG-061100-4.png)


We will need to give Jenkins the private key to connect with our ec2 instance

![](images/IMG-061100-5.png)

