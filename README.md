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