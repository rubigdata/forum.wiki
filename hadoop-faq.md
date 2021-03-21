# Hadoop

---

#### Q1: I receive the error message `connect to host 434c982d9cb4 port 22: Connection refused`, what should I do?

Because we use a rather small docker image, the SSH deamon does not restart when restarting the docker. This has to be done manually, which you can do by issuing: 

```
sudo /opt/ssh/sbin/sshd
```

---

#### Q2: Map Reduce job submitted with yarn starts, but then stalls at XX% and continuously retries to connect

![stalls-at-xx](https://github.com/rubigdata/forum-2021/blob/main/image.png?raw=true)

_This problem is not completely understood, but we have a workaround._

__Diagnosis:__

+ Running Docker along WLS2 with a machine that does not have huge resources
+ The job starts after `yarn jar` command, reports reaching 0%, maybe a higher percentage too, but no matter how long you wait, there's no real progress.
+ When you inspect the datanode logs (in `/opt/hadoop/logs`), you find many messages like this:
```
Detected pause in JVM or host machine (eg GC): pause of approximately 4477ms
```

If this looks like your problem, try one of the known workarounds:

+ use the [less resource-hungry configuration](yarn-less-resources), the recommended approach (easiest);
+ [disable yarn](yarn-stall-workaround).

---

#### Q3: After Map-reduce job fails, cannot connect to history server

_This problem is not completely understood, but we have a workaround._

__Diagnosis:__

+ Job submission seems to complete, a mapper completes or fails, but then a series of error messages appear that complain about connecting to the history server

Try to start the history server manually and try again: 

    mapred historyserver

---

#### Q4: Name node is in safe mode

Usually, the error is due to lack of disk space; check using `df -h` what the available space is on the directory where the namenode stores its data, that you can request using `hdfs getconf -confKey dfs.namenode.name.dir`. If that shows a `Use%` of `100%`, clean up some space so the namenode can be taken out of safe mode:

    hdfs dfsadmin -safemode leave

__Other options:__

A different solution is to modify `hdfs-site.xml` to specify a different `dfs.namenode.name.dir` where you do have space available.

You can find the source of the error in the logs, check with `cd /opt/hadoop/etc/hadoop ; tail hadoop-hadoop-namenode-*.log`.

---

#### Q5: Troubleshooting assistance

If you have trouble running Map Reduce job that are not yet addressed in the rest of the FAQ, please help us diagnose the root 
of the problem in more detail using the commands in the [troubleshooting HDFS guide](https://rubigdata.github.io/course/assignments/A2-troubleshooting.html).