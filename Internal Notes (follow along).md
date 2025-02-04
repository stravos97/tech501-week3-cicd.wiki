
![Pasted image 20250204144546](Pasted%20image%2020250204144546.png)We are first going to generate our own internal ssh key pair
In documentation we need to show using ssh this entire process

![Pasted image 20250204144725](Pasted%20image%2020250204144725.png)

![Pasted image 20250204145133](Pasted%20image%2020250204145133.png)

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

![Pasted image 20250204145539](Pasted%20image%2020250204145539.png)
![Pasted image 20250204145927](Pasted%20image%2020250204145927.png)

![Pasted image 20250204150331](Pasted%20image%2020250204150331.png)

![Pasted image 20250204150546](Pasted%20image%2020250204150546.png)

You then need to start the ssh key agent
```bash
eval `ssh-agent -s`
```

![Pasted image 20250204150732](Pasted%20image%2020250204150732.png)

You then need to add the private key to the ssh agent
```bash
ssh-add <private key name>
```

![Pasted image 20250204150803](Pasted%20image%2020250204150803.png)

to check if it is properly authenticated you need to run
```bash
ssh -T git@github.com
```

Setting up a repo from scratch
![Pasted image 20250204151918](Pasted%20image%2020250204151918.png)

![Pasted image 20250204151931](Pasted%20image%2020250204151931.png)

![Pasted image 20250204151946](Pasted%20image%2020250204151946.png)
If you need to change the remote origin url do:
```
git remote set-url origin git@github.com:your-username/tech501-test-ssl.git

```

![Pasted image 20250204152540](Pasted%20image%2020250204152540.png)
