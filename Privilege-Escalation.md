## Lab Setup
* Navigate to the course repository `2022-tic4301-material` and enter the command 
  ```
  vagrant up
  ```
* Login to the Kali Virtual Machine using username **vagrant** and password **vagrant**
* Copy the Docker file to your home directory using the command below
  ```
  cd ~
  cp /vagrant/Dockerfile .
  ```
  ![dockerfile-copy](img/dockerfile-copy.png)
* To build the vulnerable linux machine, use the following commands
  ```
  docker build -t vuln-linux .
  ```
  ![linux-build](img/linux-build.png)
* To login to vulnerable linux machine, use the command 
  ```
  docker run -it -h vuln-linux vuln-linux
  ```
  ![linux-login](img/linux-login.png)

## Tutorial
* When we try to login as `root` user in the linux machine , we are prompted for a password as shown below 
  ```
  su root
  ```
  ![linux-root-pwd](img/linux-root-pwd.png)
* Inspecting different files and folder permissions in the linux environment we notice that the files `/etc/passwd` and `/etc/shadow` have misconfigured permissions any user can write/modify the files. <br>
  `/etc/shadow` is the linux file that contains all the password information of all users in the system. 
  ![linux-vuln](img/linux-vuln.png)

* `/etc/passwd` stores the password hashes of all the users, we try to generate a password of our choice for root user in the system using `mkpasswd` tool in kali. 
  ```
  mkpasswd  -m sha-512 -S saltsalt -s
  ```
  When prompted for a password we enter a simple password like **pass1234**.
  ![linux-password](img/linux-password.png)
* In the vulnerable machine we copy the generated hash to `/etc/shadow` file using a command line text editor `nano`. 
  ```
  nano /etc/shadow
  ```  
  ![linux-nano](img/linux-nano.png)

* Finally we save the modified file to overwrite the changes. Now we can login to root user with the password we set. 
  ```
  su root
  ```
  ![linux-escalated](img/linux-escalated.png)

## References
* [Privilege Escalation Techniques](https://delinea.com/blog/linux-privilege-escalation)
