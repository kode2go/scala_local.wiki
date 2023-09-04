# Setup

Follow steps in [Home](https://github.com/kode2go/scala_local/wiki)

Note:
working directory of project: 

```
/home/xxx/play/play-samples/play-java-hello-world-tutorial
```

# Setup Nginx

```
sudo apt install nginx
```

```
sudo nano /etc/nginx/sites-available/play-hello-world
```

Enter and save the following:

```
server {
    listen 80;
    server_name 34.16.163.150;

    location / {
        proxy_pass http://127.0.0.1:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    location /assets {
        alias /home/xxx/play/play-samples/play-java-hello-world-tutorial/public;
    }
}
```

```
sudo ln -s /etc/nginx/sites-available/play-hello-world /etc/nginx/sites-enabled/
```

```
sudo systemctl start nginx
```

```
sudo systemctl status nginx
```

# Setup Play for deployment

1. Create secret key in project directory:

```
sbt playGenerateSecret
```

Copy the secret key and IP address and put in `conf/application.conf`:

```
# This is the main configuration file for the application.
# https://www.playframework.com/documentation/latest/ConfigFile
play.http.secret.key="xxx"
play.filters.hosts.allowed = ["xxx.xxx.xxx.xxx"]
```

3. Build project:

```
sbt dist
```

Then go to `/target/universal` and unzip: `play-java-hello-world-tutorial-1.0-SNAPSHOT.zip`:

```
unzip play-java-hello-world-tutorial-1.0-SNAPSHOT.zip
```

Might need to install `unzip`:

```sudo apt install unzip```

4. Go to unzipped directory:

Then run:

```
bin/play-java-hello-world-tutorial -Dhttp.port=9000
```

5. Will need to restart nginx:

```
sudo systemctl restart nginx
```

6. Go to browser of IP, you should see:

![image](https://github.com/kode2go/scala_local/assets/29664888/fb6089f3-2652-4c73-9f4f-59b8362cf5d6)

# Dockerize

1. Create docker file: `xxx@ubuntu-focal-1:~/play/play-samples/play-java-hello-world-tutorial$ cat Dockerfile`:

```
# Use an official OpenJDK image as the base image
FROM openjdk:11-jre-slim

# Set the working directory inside the container
WORKDIR /app

# Copy the built application package to the container
COPY target/universal/play-java-hello-world-tutorial-1.0-SNAPSHOT.zip .

# Install unzip
RUN apt-get update && apt-get install -y unzip

# Extract the application package
RUN unzip play-java-hello-world-tutorial-1.0-SNAPSHOT.zip && rm play-java-hello-world-tutorial-1.0-SNAPSHOT.zip

# Update the working directory to the extracted directory
WORKDIR /app/play-java-hello-world-tutorial-1.0-SNAPSHOT

# Set the entry point for the container
CMD ["./bin/play-java-hello-world-tutorial", "-Dhttp.port=9000"]
```

2. Build:

```
sudo docker build -t play-app:1.0 .
```

3. Run:

```
sudo docker run -p 9000:9000 play-app:1.0
```

Run in background:

```
sudo docker run -d -p 9000:9000 play-app:1.0
```


# Nginx Debug

```
sudo systemctl disable nginx
sudo systemctl restart nginx
sudo systemctl start nginx
sudo systemctl status nginx
sudo systemctl stop nginx
sudo tail -f /var/log/nginx/error.log
```