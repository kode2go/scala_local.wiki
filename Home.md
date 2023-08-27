# Getting started with Scala

Environment:
- Ubuntu 22.04

# Installation


```
https://www.scala-sbt.org/download.html
```
https://www.linode.com/docs/guides/play-framework-build-a-website/

1. Install Java:

```
sudo apt-get update

```

```
sudo apt install default-jre
```

2. Steps to install Scala Play Framework:

```
echo "deb https://repo.scala-sbt.org/scalasbt/debian all main" | sudo tee /etc/apt/sources.list.d/sbt.list
```

```
echo "deb https://repo.scala-sbt.org/scalasbt/debian /" | sudo tee /etc/apt/sources.list.d/sbt_old.list
```

```
curl -sL "https://keyserver.ubuntu.com/pks/lookup?op=get&search=0x2EE0EA64E40A89B84B2DF73499E82A75642AC823" | sudo apt-key add
```

```
sudo apt-get update
```

```
sudo apt-get install sbt
```

3. Try example projects:

```
git clone https://github.com/playframework/play-samples.git
```

```
cd play-samples/play-scala-hello-world-tutorial
```

```
sbt run
```

Play serves the application on `localhost:9000`

![image](https://github.com/kode2go/scala_local/assets/29664888/aa261d25-f05a-457f-968c-b98dcfe3f824)



# References

https://www.scala-sbt.org/download.html

https://www.linode.com/docs/guides/play-framework-build-a-website/

------------------

# Learning References:
https://www.w3schools.blog/scala-tutorial
https://ide.geeksforgeeks.org/online-scala-compiler