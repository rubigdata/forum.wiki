# Yarn with less resources

_Preferred solutions if your host machine is not that powerful, and you see problems such as those reported in the Hadoop FAQ Q2._

## Use new docker image

Create your container from the updated assignment 2 course image, `rubigdata/course:a2-v2`, using the following command:

```
docker create --name hello-hadoop -it -p 8088:8088 -p 9870:9870 rubigdata/course:a2-v2
```

You can then follow the tutorial without any other modifications.

### Troubleshouting

If you get the error `Error response from daemon: Conflict. The container name "/hello-hadoop" is already in use`, when you create the new course container, you should of course remove the previous container. Copy your files (e.g., an adapted `WordCount.java`) from the container into the local filesystem before you remove it; then issue:

    docker rm hello-hadoop

If your available diskspace is also rather low, you may want to manually remove the previous image:

    docker rmi rubigdata/course:a2

### What's new?

The resources that `yarn` can claim for Map Reduce jobs have been significantly lowered in the `yarn-site.xml` and `mapred-site.xml` files in `/opt/hadoop/etc/hadoop` in the container.

I cannot tune the general setup to all possible student machines, but if you want to make modifications: you can increase the memory and CPU resources to better match your machine and run jobs faster by editing those files.