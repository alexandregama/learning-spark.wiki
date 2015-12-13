### Spark from Docker Container

You can use a docker container to work with Spark. There are a lot of images but without an official imagem. We can work with **sequenceiq/spark** that has more stars than others.

#### Getting image from registry

```bash
$ docker pull sequenceiq/spark
```

#### Starting the spark container using the image 
```bash
$ docker run -it -p 8088:8088 -p 8042:8042 -h sandbox sequenceiq/spark /bin/bash
```

#### Spark Directory

You can see spark directory into
```bash
/usr/local/spark-1.1.1-bin-hadoop2.4
```

#### Starting Spark Shell to use shell with Scala

You need to go into Spark **bin** directory

```bash
$ cd /usr/local/spark-1.1.1-bin-hadoop2.4/bin
```

And then start **spark-shell** script

```bash
$ ./spark-shell
```

#### Is everything working fine?

You can check just typing the following:

```bash
$ scala> sc.parallelize(1 to 1000).count()
```


