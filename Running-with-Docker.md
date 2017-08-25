Muon can be run in a Docker container.

In the attached `Dockerfile` we use Env variables configuration injection intentionally in case the docker container needs to be orchestrated by tools like Docker-Compose or Kubernetes.

## Configuration

For more details about Env-based configuration check the wiki page [[Configuration management|Configuration-management]].

Here is how the application is configured inside the Dockerfile:
```
...
ENV DB_HOSTNAME="localhost"
ENV DB_PORT="5432"
ENV DB_NAME="travis_ci_test"
ENV DB_USERNAME="postgres"
ENV DB_PASSWORD=""
ENV DB_TYPE="postgres-hikari"
...
```


## Base image
The base image is the official OpenJDK/8-JRE-Alpine. Only the JRE is required to run a compiled JAR file. The user can switch base image at will with any of the other Java 8 images , both JRE or JDK, Ubuntu-based or Alpine-based.

The chosen JRE base image weights about 80 Megabytes; the JDK version weights about 100 Megabytes.

Here is the link at OpenJDK's [DokerHub page](https://hub.docker.com/_/openjdk/). 