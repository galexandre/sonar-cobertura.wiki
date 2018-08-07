# How to do an integration test localy using docker

In this page I will detail how to do an integration test using docker. Integration tests are important for the stability of the plugin. I encourage people to do one test before doing any pull request.

## 1 - Prerequirement

The first, and only, requirement is to have Docker install on your computer. You can find more details about doing this installation [here](https://docs.docker.com/install/). 

## 2 - Creation of the instance

Copy the following lines into a file called `docker-compose.yml`. However, you will need to change the line where the volumes are defnied. Place the path to a directory where the plugin will be generated (e,g `/user/blabla/projects/sonarqube/extensions`). 

```YAML
version: '3'
services:
  sonarqube:
    container_name: sonarqube
    image: sonarqube
    ports:
     - "9000:9000"
    links:
     - db
    environment:
     - SONARQUBE_JDBC_URL=jdbc:postgresql://db:5432/sonar
    volumes:
     - /mypath/sonarqube/extensions:/opt/sonarqube/extensions

  db:
    container_name: postgres
    image: postgres
    environment:
     - POSTGRES_USER=sonar
     - POSTGRES_PASSWORD=sonar
```

Then, generate the `jar` of the plugin and place it in the directory. Finally, you just need to do the following command in your terminal: `docker-compose up` to start the instance.

## 3 - Test

Now, you can do a test, verifying the stability of the plugin. There is a test project in the project you can use it, you can also do that in the "main part of the project". The command to use is:
```bash
mvn clean install cobertura:cobertura -Dcobertura.report.format=xml sonar:sonar -Dsonar.host.url=http://localhost:<port>
```
You should have the report in yous instance. 