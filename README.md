# Docker CMDs to run the application

1. To create the network inside docker
   - > docker network create springboot-mysql-net
2. To pull the mysql docker image
   - > docker pull mysql:latest
3. Run docker container from mysql image
   - > docker run --name mysqldb --nerwork springboot-mysql-net -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=employeedb -d mysql
4. For login to mysql docker container
   - > docker exec -it mysqldb bash
5. Build the application as docker image (run the cmd from project root dir)
   - > docker build -t springboot-restful-webservices .
6. Run the application container inside the network that we created
   - > docker run --network springboot-mysql-net --name springboot-mysql-container -p 8080:8080 -d springboot-restful-webservices
7. To see the live logs
   - > docker logs -f <Container ID>
8. Start test application from postman client
   - > Ex(Method: POST): URL: localhost:8080/api/users
   - > body: {
     "firstName": "deepak",
     "lastName": "k",
     "email": "deepak@gmail.com"
     }
     

## Run with docker-compose file
### Note: If we are running with docker-compose then we can ignore the above CMDs, why because docker-compose will do all the above works like:
#### 1. mysql image pull, create the image with the above properties like MYSQL_ROOT_PASSWORD and all
#### 2. Also make sure to remove all the images we created from above listed CMDs before running the docker-compose file

### CMDs to run the docker-compose file

1. To pull and start all the images in the docker-compose file run this cmd
   - > docker compose up
2. To check the running container run the bellow cmd
   - > docker ps
3. To see the live logs
    - > docker logs -f <Container ID>
4. Start test application from postman client
    - > Ex(Method: POST): URL: localhost:8080/api/users
    - > body: {
      "firstName": "deepak",
      "lastName": "k",
      "email": "deepak@gmail.com"
      }