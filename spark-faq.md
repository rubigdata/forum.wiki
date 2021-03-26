# Spark

---

#### Q1: Zeppelin terminal on http://localhost:9001/ is not loading

It may happen that, after successfully setting up and starting the hey-spark docker container, your browser is unable to show the Apache Zeppelin interface. This might occur because localhost is referring to the wrong ip address, because of a rights problem, or because for example a firewall is blocking access to it. A quick fix may be to access the interface through http://0.0.0.0:9001/ instead. This will try all local ip addresses, rather than just what localhost is referring too.

If you are running docker commands, like `docker start`, using `sudo`, a cleaner solution is to run the docker commands as a user instead of as `root`. To do this, first create a usergroup called 'docker':

```sudo groupadd docker```

This group might already exist, that is not a problem. Next, add your username to the docker group:

```sudo usermod -aG docker $USER```

`$USER` is recognized by linux and will be replaced by the current logged in user. If you want to add another user, you can replace `$USER` by the username.

After rebooting your system (or virtual machine), you should now be able to run docker without `sudo`, and also be able to open http://localhost:9001/ in your browser (after running `docker start hey-spark`).
