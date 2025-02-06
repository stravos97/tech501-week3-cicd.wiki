

### Our Jenkins Architecture

Git is a distrubuted VCS and you only get the true benifit once you push the changes to a remote repo

![](images/IMG-061136.png)

![](images/IMG-061132.png)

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

Need to look at the difference between Contionous Delivery/Deployment

Continous delivery is deployment of the code into a test environment. It means having the code ready to be tested. The code is always ready tto be deployed

Continous Delivery has some sort of approval before going to prod. Continous deployment means it can be pushed straight to production 

delivery is ready to deploy an artifact, and deployment is the code with the end user. the continous feedback loops of end user reports a poblem. the dev fixes it., pushes and starts a jenkins job, it ends on the end user's system

