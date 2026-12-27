## Docker 101

### What is Docker?

Docker is a tool that packs an application with its entire code, libraries and runtime. Basically it's like a container and it can run anywhere.

### Why we need Docker?

1. Different nodejs versions while using application.
2. Missed any dependencies during app initialisation.
3. OS mismatch.
4. To simplify deployments.

### Architecture of Docker => how Docker works

1. Docker image => Docker engine => Runs on Host OS that manages all containers.
2. Your app lives in a container, isolated from the Host.
3. Multiple container can run in parallel.
4. Docker client connects to a Docker daemon and the daemon creates a new container from the Docker image.
5. When then image outputs the code via the container, the Docker image transmits the output to the daemon and then the daemon streams the output into the Docker client and the client outputs the result in the terminal

Docker Client => Docker Daemon => Docker Container: Docker Image => Docker Daemon => Docker Client => Terminal 6. Docker image => package/blueprint from Docker hub contains the application files, dependency packages like a zip file. 7. Docker container => running instance of the Docker image 8. Docker engine => pulled, run the Docker image and streams it via Docker daemon into the terminal.

#### Commands:

```bash
docker run -d -p 8080:80 <docker-image-name>
```

<b>Explanation:</b>

<ul>
    <li>-d: stands for detach mode i.e. runs in the background</li>
    <li>-p: stands for port mapping</li>
    <li>8080: Host port number</li>
    <li>80: Docker Container port number</li>
    <li>docker-image-name : image name e.g. ngnix</li>
</ul>
Note: Use docker run <image> only when you want to create a new container from an image.
<br/>
<br/>

```bash
docker build -t <docker-image-name>
```

<b>Explanation:</b> Building any project via Docker
<br/>
<br/>

```bash
docker run -p 8080:80 --name <container_name> --env-file <env_file_name> <docker-image-name>
```

<b>Explanation:</b> Running an application in a Docker container using it's .env file
<br/>
<br/>

```bash
docker ps
```

<b>Explanation:</b> list/shows only the running containers.
<br/>
<br/>

```bash
docker ps -a
```

<b>Explanation:</b> list all containers.
<br/>
<br/>

```bash
docker stop <container_id>
```

<b>Explanation:</b> Stop Docker container(s).
<br/>
<br/>

```bash
docker start <container_id or container_name>
```

<b>Explanation:</b> Start Docker container(s).
<br/>
<br/>

```bash
docker restart <container_id or container_name>
```

<b>Explanation:</b> Find its name or ID with docker ps -a. To stop and start it again.
<br/>
<br/>

```bash
docker start -a <container_id or container_name>
```

<b>Explanation:</b> To start and execute a Docker image via a Docker container.
<br/>
<br/>

```bash
docker rm <container_id>
```

<b>Explanation:</b> Remove/Delete any specific Docker container.
<br/>
Note: First stop and then remove any Docker container. If you want to force remove the Docker container without stopping the container then use -f flag.
<br/>
<br/>

```bash
docker container prune
```

<b>Explanation:</b> Stop all the Docker containers.
<br/>
<br/>

```bash
docker rmi <image-name>
```

<b>Explanation:</b> Remove Docker image(s).
<br/>
<br/>

```bash
docker rmi -f <image-name>
```

<b>Explanation:</b> Force remove Docker image(s).
<br/>
<br/>

### Docker Compose

Tool to define multi container apps in a single yaml (docker-compose.yml)

```bash
docker compose up --build
docker compose up --build -d
docker compose down
docker compose logs
docker compose logs <front-end>
```
