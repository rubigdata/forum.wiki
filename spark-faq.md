# Spark

---

#### Q1: Zeppelin terminal on http://localhost:9001/ is not loading

It may happen that, after successfully setting up and starting the hey-spark docker container, your browser is unable to show the Apache Zeppelin interface. This might occur because localhost is referring to the wrong ip address, because of a rights problem, or because for example a firewall is blocking access to it. A quick fix may be to access the interface through http://0.0.0.0:9001/ instead. This will try all local ip addresses, rather than just what localhost is referring too.

If you are running docker commands, like `docker start`, using `sudo`, a cleaner solution is to run the docker commands as a user instead of as `root`. To do so you can follow this answer: [How do I put myself in the docker group](https://github.com/rubigdata/forum-2021/wiki/docker-faq#q2-how-do-i-put-myself-in-the-docker-group)