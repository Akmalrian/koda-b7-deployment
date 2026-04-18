# Minitask : File Permissions & Ownership Practice

## 1. Initial setup (create users, group and directory based on scenario)
- user@LAPTOP-D4F1LRNB:~$ sudo useradd koda
- user@LAPTOP-D4F1LRNB:~$ sudo passwd koda
- user@LAPTOP-D4F1LRNB:~$ sudo useradd dako
- user@LAPTOP-D4F1LRNB:~$ sudo passwd dako
- user@LAPTOP-D4F1LRNB:~$ sudo groupadd devteam
- user@LAPTOP-D4F1LRNB:~$ sudo usermod -aG devteam koda
- user@LAPTOP-D4F1LRNB:~$ sudo usermod -aG devteam dako
- user@LAPTOP-D4F1LRNB:~$ mkdir -p srv/project
- user@LAPTOP-D4F1LRNB:~$ cd srv/projectX

## 2. Make koda the owner and devteam the group owner of /srv/projectX
- user@LAPTOP-D4F1LRNB:~/srv/projectX$ sudo chown koda:devteam .

## 3. Restricting access
- user@LAPTOP-D4F1LRNB:~/srv/projectX$ sudo chmod 750 .

## 4. As user koda, create the following structure
- user@LAPTOP-D4F1LRNB:~/srv/projectX$ su koda
- koda@LAPTOP-D4F1LRNB:/home/user/srv/projectX$ mkdir src data
- koda@LAPTOP-D4F1LRNB:/home/user/srv/projectX$ touch README.md src/app.sh data/input.txt

## 5. Fixing permissions
- koda@LAPTOP-D4F1LRNB:/home/user/srv/projectX$ chmod ug+x,o-x src/app.sh

## 6. Protecting sensitive data
- koda@LAPTOP-D4F1LRNB:/home/user/srv/projectX$ chmod a=,u=rw data/input.txt

## 7. Allow group collaboration
- koda@LAPTOP-D4F1LRNB:/home/user/srv/projectX$ chown -R :devteam src
- koda@LAPTOP-D4F1LRNB:/home/user/srv/projectX$ chmod -R g=rwx src

## 8. Change ownership too
- koda@LAPTOP-D4F1LRNB:/home/user/srv/projectX$ chown -R koda:devteam .

## 9. Prevent accidental deletion
- koda@LAPTOP-D4F1LRNB:/home/user/srv/projectX$ chmod -R o= .

## 10. Make Readme read-only
- koda@LAPTOP-D4F1LRNB:/home/user/srv/projectX$ chmod a=r,u+w README.md

## 11. Resignation and project handover
- koda@LAPTOP-D4F1LRNB:/home/user/srv/projectX$ exit
- user@LAPTOP-D4F1LRNB:~/srv/projectX$ sudo chown -R dako .
- user@LAPTOP-D4F1LRNB:~/srv/projectX$ su dako
- $ ls -la

![alt text](image.png)