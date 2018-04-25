## Easy to deploy the application online -
[Docker Playground](https://labs.play-with-docker.com) is a free IaaS(InfrastructureAsAService) platform where you can freely create many virtual machines easily. It is very simple to use as the console can be accessed from the browser. Each virtual machine supports Docker and Git by default.

### Steps:
* Login to "[Docker Playground](https://labs.play-with-docker.com)" (You have to signup for the first time)
![Docker Playground](https://github.com/ravikalla/images/blob/master/online-bank/1.png)
* Click on "Add New Instance" button to create a new VirtualMachine. You will see a linux console on the right hand side of the window.
![Add new instance button](https://github.com/ravikalla/images/blob/master/online-bank/2.png)
* In the console, you can start the "Online Bank" application by executing below commands
* Start "MySQL" database
```
docker run --detach --name=bankmysql --env="MYSQL_ROOT_PASSWORD=root" -p 3306:3306 mysql:5.7.22
```
![Start MySQL server](https://github.com/ravikalla/images/blob/master/online-bank/3.png)
* Download the application code that has SQL scripts in it -
```
git clone https://github.com/ravikalla/online-bank.git
```
![Download the application](https://github.com/ravikalla/images/blob/master/online-bank/4.png)
* Execute SQL scripts in MySQL server -
```
cd online-bank
docker exec -i bankmysql mysql -uroot -proot < sql_dump/onlinebanking.sql
```
![Run SQL scripts in MySQL server](https://github.com/ravikalla/images/blob/master/online-bank/5.png)
* Start the application using its Docker Image from DockerHub -
```
docker run --detach -p 8888:8888 --link bankmysql:localhost -t ravikalla/online-bank:latest
```
![Start the application](https://github.com/ravikalla/images/blob/master/online-bank/6.png)
* Notice that the link of port 8888 is enabled at the top of the page as the application started in previous step.
![See 8888 port enabled ](https://github.com/ravikalla/images/blob/master/online-bank/7.png)
* Click 8888 link in above screen to open the application -
![Open the application](https://github.com/ravikalla/images/blob/master/online-bank/8.png)
* Login with the default credentials "Admin/password" in above screen
* You will log into the application home screen -
![Open the application](https://github.com/ravikalla/images/blob/master/online-bank/9.png)

#### Congrats! Your application is up and running.