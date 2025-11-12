☕ Java + MySQL + PhpMyAdmin – Dockerized Application

This project demonstrates how I containerized a Java application with a MySQL database and PhpMyAdmin UI using Docker and Docker Compose.
It walks through local setup, image building, repository integration, and deployment on a remote server.

🧩 Tech Stack

Backend: Java (Spring Boot)

Database: MySQL

Database UI: PhpMyAdmin

Containerization: Docker, Docker Compose

Build Tool: Gradle

🚀 Project Overview

This project was part of my DevOps practice on containerization and orchestration using Docker.
It covers:

Setting up a Java–MySQL environment locally

Creating Docker images for the application

Managing containers with Docker Compose

Pushing images to a remote repository

Deploying the entire stack on a remote Linux server

🧱 Exercise 0: Repository Setup
# Clone base repository
git clone git@gitlab.com:twn-devops-bootcamp/latest/07-docker/docker-exercises.git
cd docker-exercises

# Remove old Git reference and initialize a new one
rm -rf .git
git init
git add .
git commit -m "initial commit"

# Push to personal GitLab repository
git remote add origin git@gitlab.com:{gitlab-user}/{gitlab-repo}.git
git push -u origin master


Environment variables are defined in:
src/main/java/com/example/DatabaseConfig.java

🐬 Exercise 1: Run MySQL and Java Application
docker run -p 3306:3306 \
--name mysql \
-e MYSQL_ROOT_PASSWORD=rootpass \
-e MYSQL_DATABASE=team-member-projects \
-e MYSQL_USER=admin \
-e MYSQL_PASSWORD=adminpass \
-d mysql

Build and Run Java App
gradle build

export DB_USER=admin
export DB_PWD=adminpass
export DB_SERVER=localhost
export DB_NAME=team-member-projects

java -jar build/libs/docker-exercises-project-1.0-SNAPSHOT.jar

🧠 Exercise 2: Start PhpMyAdmin
docker run -p 8083:80 \
--name phpmyadmin \
--link mysql:db \
-d phpmyadmin/phpmyadmin


Access the UI:
👉 http://localhost:8083

Login with:

admin / adminpass

root / rootpass

⚙️ Exercise 3: Use Docker Compose for MySQL and PhpMyAdmin

docker-compose.yaml

version: '3'
services:
  mysql:
    image: mysql
    ports:
      - 3306:3306
    environment:
      - MYSQL_ROOT_PASSWORD=rootpass
      - MYSQL_DATABASE=team-member-projects
      - MYSQL_USER=admin
      - MYSQL_PASSWORD=adminpass
    volumes:
      - mysql-data:/var/lib/mysql
    container_name: mysql

  phpmyadmin:
    image: phpmyadmin
    environment:
      - PMA_HOST=mysql
    ports:
      - 8083:80
    container_name: phpmyadmin

volumes:
  mysql-data:
    driver: local


Run both containers:

docker-compose -f docker-compose.yaml up

☕ Exercise 4: Dockerize the Java Application

Dockerfile

FROM openjdk:17.0.2-jdk
EXPOSE 8080
RUN mkdir /opt/app
COPY build/libs/docker-exercises-project-1.0-SNAPSHOT.jar /opt/app
WORKDIR /opt/app
CMD ["java", "-jar", "docker-exercises-project-1.0-SNAPSHOT.jar"]

📦 Exercise 5: Build and Push Java Image
gradle build
docker build -t {repo-name}/java-app:1.0-SNAPSHOT .
docker push {repo-name}/java-app:1.0-SNAPSHOT

🧩 Exercise 6: Combine All Services with Docker Compose

docker-compose-with-app.yaml

version: '3'
services:
  my-java-app:
    image: java-mysql-app:1.0
    environment:
      - DB_USER=${DB_USER}
      - DB_PWD=${DB_PWD}
      - DB_SERVER=${DB_SERVER}
      - DB_NAME=${DB_NAME}
    ports:
      - 8080:8080
    container_name: my-java-app
    depends_on:
      mysql:
        condition: service_healthy

  mysql:
    image: mysql
    ports:
      - 3306:3306
    environment:
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
      - MYSQL_DATABASE=${DB_NAME}
      - MYSQL_USER=${DB_USER}
      - MYSQL_PASSWORD=${DB_PWD}
    volumes:
      - mysql-data:/var/lib/mysql
    container_name: mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5

  phpmyadmin:
    image: phpmyadmin
    ports:
      - 8083:80
    environment:
      - PMA_HOST=${PMA_HOST}
      - PMA_PORT=${PMA_PORT}
      - MYSQL_ROOT_PASSWORD=${MYSQL_ROOT_PASSWORD}
    container_name: phpmyadmin
    depends_on:
      - mysql

volumes:
  mysql-data:
    driver: local


Run all containers:

export DB_USER=admin
export DB_PWD=adminpass
export DB_SERVER=mysql
export DB_NAME=team-member-projects
export MYSQL_ROOT_PASSWORD=rootpass
export PMA_HOST=mysql
export PMA_PORT=3306

docker-compose -f docker-compose-with-app.yaml up

🌐 Exercise 7: Deploy to Remote Server
Configure Insecure Docker Registry
# /etc/docker/daemon.json
{
  "insecure-registries": ["{repo-address}:{repo-port}"]
}

sudo service docker restart
docker info

Build and Push from Local
docker login {repo-address}:{repo-port}

gradle build
docker build -t {repo-name}/java-app:1.0-SNAPSHOT .
docker push {repo-name}/java-app:1.0-SNAPSHOT

Deploy on Server
scp -i ~/.ssh/id_rsa docker-compose.yaml {server-user}@{server-ip}:/home/{server-user}
ssh {server-user}@{server-ip}


Set environment variables as before and run:

docker-compose -f docker-compose-with-app.yaml up


Access the app:
👉 http://{server-ip}:8080

✅ Outcome

By completing this project, I gained hands-on experience with:

Building and containerizing Java applications

Running multi-container applications with Docker Compose

Managing environment variables for linked containers

Pushing and pulling Docker images from a private repository

Deploying applications on a remote Linux server


