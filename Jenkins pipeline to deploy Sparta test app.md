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