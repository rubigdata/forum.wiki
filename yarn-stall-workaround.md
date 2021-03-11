# Yarn Stall Workaround

_Only do this when you are having the problems reported in the Hadoop FAQ Q2._

## Remove yarn configuration

We will remove yarn from the container, and submit runs directly to Map Reduce, as follows:

```
cd /opt/hadoop/etc/hadoop
sudo mv yarn-site.xml yarn-site.xml.orig
sudo mv mapred-site.xml mapred-site.xml.orig
```

For the `sudo` command, you need the password: `rubigdata2021`.

## Use `hadoop` instead of `yarn`

Now, do not submit your jobs with `yarn jar ...`, but replace `yarn` by `hadoop`.
For example:

```
hadoop jar /opt/hadoop/share/hadoop/mapreduce/hadoop-mapreduce-examples-3.2.2.jar pi 16 10000
```