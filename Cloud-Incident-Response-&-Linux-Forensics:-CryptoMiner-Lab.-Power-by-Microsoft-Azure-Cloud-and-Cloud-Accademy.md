[Link](https://cloudacademy.com/lab/cloud-incident-response-forensics-intermediate-lab/part-1-linux-log-analysis/)
## Part 1: Linux Log Analysis
- ```cat /var/log/auth.log```
- ```cat /var/log/audit/audit.log | grep EXECVE```
- ```aureport --comm --summary```
- ```history```

## Part 2: Docker Log Analysis
Let's check the ip of the container
```bash
docker ps
CONTAINER ID        IMAGE                         COMMAND                  CREATED             STATUS              PORTS                NAMES
2a675a4d5e0b        alexellis2/cpu-opt:2018-1-2   "./cpuminer -a crypt…"   9 minutes ago       Up 8 minutes                             miner.rimai7qpnu19l451wihgd5amy.xh7256yyvilljdbphh59vu7fe
3ecbec51820e        debian                        "/bin/bash"              4 weeks ago         Up 9 minutes        0.0.0.0:80->80/tcp   hopeful_bose
```
```
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' CONTAINER ID
```
Then we inspect the logs
```
docker logs --details 2a675a4d5e0b
```
```
  **********  cpuminer-opt 3.7.8  ***********
      A CPU miner with multi algo support and optimized for CPUs
      with AES_NI and AVX2 and SHA extensions.
      BTC donation address: 12tdvfF7KmAsihBXQXynT6E6th2c2pByTT

 CPU: Intel(R) Xeon(R) CPU E5-2673 v4 @ 2.30GHz.
 SW built on Jan  2 2018 with GCC 5.4.0.
 CPU features: SSE2 AES AVX AVX2.
 SW features: SSE2 AES AVX AVX2.
 Algo features: SSE2 AES.
 Start mining with AES SSE2.

 [2020-04-18 17:24:46] Starting Stratum on stratum+tcp://cryptonight.use.nicehash.com:3355
 [2020-04-18 17:24:46] 2 miner threads started, using 'cryptonight' algorithm.
```
Then, use docker attach to attach your terminal’s standard input, output, and error
```
docker attach 3ecbec51820e
root@3ecbec51820e:/# cat /var/log/auth.log
Mar 18 14:28:30 /var/www/html/hackable/uploads/reverse-TCP.php sshd[16739]: pam_unix(sshd:session): session opened by (uid=0)
```

## Part 3: Forensic Analysis Report
1. Provide a brief background on the situation. This should involve details on the company, the cloud environment they are using, types of usage and a brief non-technical overview of the incident and attack.
2. Provide the objectives the investigation set out to solve. When answering, consider the structure of the labs and what each one aimed to find out.
3. Provide your findings. This should be a technical but non-specific overview of the structure of the attack: say how the hacker gained access, their action in the container and host machine respectively, and their overall objective. Also comment on whether the attacker was successful in achieving their overall objective (bear in mind the Docker logs for the container they installed, specifically the repeated error messages). 
4. Next you will give a technical breakdown of the attack
5. Provide a technical breakdown of how the attacker gained access, consider the following:
a. What in the container was exploited?
b. What did the attacker inject into the machine?
c. How did the injected file give the attacker access?
6. Provide a technical breakdown of what the attacker did inside the container, consider the following:
a. What commands did the attacker run?
b. What did these commands do?
c. What was the aim of this stage of the attack?
d. What about the container made it easy for the attacker to install and execute their attack? (Consider whether or not the container had a user password or any user privilege restrictions)
e. What effect did the lack of user authorisation have on the authorisation logs? 

7. Provide a technical breakdown of what the attacker did inside the host machine, consider the following:
a. What commands did the attacker run?
b. What difference between the host machine and container meant that the attacker’s commands were visible in the authorisation logs?
c. What about the host machines user account made it easy for the attacker to run privileged commands? (Consider whether or not the user account had a password and whether or not it was in the sudoers group)
d. What did the attacker do with Docker?
e. What was the purpose of the container the attacker installed?
f. What about the Docker logs suggests that the attacker’s container was unsuccessful in fulfilling its purpose?
8. Finally, make some suggestions post incident response, on policy and system improvements that CodeTech and the host company could make to prevent such an attack in the future. Consider the following:
a. What about CodeTechs relaxed software policy led to the container being compromised? What changes would have prevented this?
b. What security issues did the lack of authentication on the container present? What could be changed to remedy this?
c. What effect did the user account policy on the host machine have in aiding the attacker? (Consider the password policy and whether or not the user account has super user privileges)

**Answers to the questions are as follows:**
```
1
Any brief that correctly identifies the following aspects is sufficient:
Company is CodeTech
Container is used for development
An employee installed DVWA on the container
DVWA was exploited to gain access to the machine and an exploit was run to escape to the host and attempt to install mining software.

2
The objectives were to figure out three things:
How the attacker gained access
What the attacker did in the container
What the attacker did in the host

3
Any summary of the events as discovered in the labs is sufficient (so long as they do not go into technical specifics yet)

5
The Damn Vulnerable Web Application
A PHP file
The file created a reverse-TCP connection to the attackers machine, giving them access

6
The attacker ran the three commands described in the guide: installing go, installing BotB and running BotB
These commands installed and ran a program that broke the attacker out of the container into the host machine
The aim of this stage of the attack was to gain access to the host machine
The container has no password or user privilege restrictions which made it easy for the attacker to do what they wanted
The lack of privilege restrictions meant that no (usually privileged) commands that the attacker ran were logged to the auth log

7
The attacker enabled docker swarm and started a container using docker service
The host machine had restricted user privileges so the attacker had to use sudo, meaning the commands showed in the auth logs
The user account had no password yet had superuser privileges which made it easy for the attacker to do what they wanted
The attacker enabled docker swarm so that they could run their mining container
The container they installed was a crypto-miner
The container failed to connect to the mining network so it could not mine

8
The fact that CodeTech allowed the developers free-reign to install what they want on the container led to John’s installation of DVWA and hence the attack. The company should implement a stricter policy so that employees cannot install anything they want and put the company at risk.
The lack of authentication in the container meant that the attacker got free-reign over the container and could do whatever they wanted. The company should create additional user accounts with passwords and set-up user groups so that it is not as simple to control the entire container.
The combination of the user account having no password yet having superuser privileges gave the attacker free-reign over the host machine. The host company should add a password to the user account (root already has a password) and/or remove it from the sudoers group.
```