# Hadoop

---


__Q1:__ I receive the error message `connect to host 434c982d9cb4 port 22: Connection refused`, what should I do?

__A1:__

Because we use a rather small docker image, the SSH deamon does not restart when restarting the docker. This has to be done manually, which you can do by issuing: 

```
sudo /opt/ssh/sbin/sshd