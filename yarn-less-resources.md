# Yarn with less resources

_Preferred solutions if your host machine is not that powerful, and you see problems such as those reported in the Hadoop FAQ Q2._

## Use new docker image

Create your container from the updated assignment 2 course image, `rubigdata/course:a2-v2`, using the following command:

```
docker create --name hello-hadoop -it -p 8088:8088 -p 9870:9870 rubigdata/course:a2-v2
```

For the rest, you can follow the tutorial without further modifications.

## What's new?

I have made specific statements about the resources that `yarn` can manage, adapting the `yarn-site.xml` and `mapred-site.xml` files in `/opt/hadoop/etc/hadoop` in the container.