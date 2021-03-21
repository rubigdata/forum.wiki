# Yarn with less resources

_Preferred solutions if your host machine is not that powerful, and you see problems such as those reported in the Hadoop FAQ Q2._

## Use new docker image

Create your container from the updated assignment 2 course image, `rubigdata/course:a2-v2`, using the following command:

```
docker create --name hello-hadoop -it -p 8088:8088 -p 9870:9870 rubigdata/course:a2-v2
```

For the rest, you can follow the tutorial without further modifications.

If you get the error `Error response from daemon: Conflict. The container name "/hello-hadoop" is already in use`, you should of course remove the previous container using `docker rm hello-hadoop`; do make sure that you copy files (e.g., your adapted `WordCount.java`) that you created inside the container into the local filesystem before you remove it though!

## What's new?

The resources that `yarn` can claim for Map Reduce jobs have been significantly lowered in the `yarn-site.xml` and `mapred-site.xml` files in `/opt/hadoop/etc/hadoop` in the container.

I cannot tune the general setup to all possible student machines, but if you want to make modifications: you can increase the memory and CPU resources to better match your machine and run jobs faster by editing those files.