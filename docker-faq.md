# Docker

First of all, read [the Docker text about containers](https://www.docker.com/resources/what-container).

---

__Q1:__ Starting `docker` in WSL2 gives an error message.

__A1:__
Possible issues:
1. You may need to do sudo docker - if so, add yourself to the docker group according to the instructions in __Q2__.
1. The Docker server is not yet started - look in the system tray to find the Docker icon.

---

__Q2:__ How do I put myself in the `docker` group?

__A2:__

Add the group if it does not yet exist:

```
sudo groupadd docker
```

Add yourself to the group (the `-a` is important or you may lock yourself out of administration rights):

```
sudo usermod -aG docker ${USER}
su -s ${USER}
```
If the `su -s` fails, just quit your terminal and start another one, and if that still does not help, logout and login again.
Now test for success:

```
docker run hello-world
```

__Q3:__ I receive the error message `connect to host 434c982d9cb4 port 22: Connection refused`, what should I do?

__A3:__

Because we use a rather small docker image, the SSH deamon does not restart when restarting the docker. This has to be done manually, which you can do by issuing: 

```
sudo /opt/ssh/sbin/sshd
```

---

_Please add a Q&A pair when you have seen a question and know the answer!_