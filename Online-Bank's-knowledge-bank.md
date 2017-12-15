Welcome to the online-bank wiki!

## Application features -
1. Money deposit and withdrawal
2. Transfer money between our own Savings and Checkings account
3. Transfer money to someone else
4. Schedule an appointment

## Application Technical Features -
1. Entire application is written in "[SpringBoot](https://projects.spring.io/spring-boot/)"
2. UI is developed with "[Thymeleaf](https://springframework.guru/spring-boot-web-application-part-2-using-thymeleaf/)"
3. Most of the functionalities(like Deposit, Withdraw, Transfer, BookAppointment etc..) are exposed as "[Spring RESTful Web Services](https://spring.io/guides/gs/rest-service/)" - (Eg: [AccountController.java](https://github.com/ravikalla/online-bank/blob/master/src/main/java/in/ravikalla/cloudBank/controller/AccountController.java#L67))
4. Behavior Driven Development(BDD) is supported with "[Cucumber](https://cucumber.io)"() - (Eg: [DepositFeature](https://github.com/ravikalla/online-bank/blob/master/src/test/resources/features/CheckingsAccountActivities.feature#L4), [DepositStepDefinition](https://github.com/ravikalla/online-bank/blob/master/src/test/java/in/ravikalla/cloudBank/stepdef/DepositCheckCheckAccStep.java#L92))
5. Inorder to replicate external webservice calls while testing, "[Hoverfly](https://hoverfly.io)" is used to virtualize the REST webservices - (Eg: [BDDTest.java](https://github.com/ravikalla/online-bank/blob/master/src/test/java/in/ravikalla/cloudBank/BDDTest.java#L55))
6. Containerization is supported with Docker - (Eg: [Dockerfile](https://github.com/ravikalla/online-bank/blob/master/Dockerfile))

## Continuous Integration -
Continuous Integration('CI') is a DevOps software development practice where developers regularly merge their code changes into a central repository, after which automated builds and tests are run. The key goals of 'CI' are to find and address bugs quicker, improve software quality, and reduce the time it takes to validate and release new software updates. With 'CI', developers frequently commit to a shared repository using a version control system such as Git. Prior to each commit, developers may choose to run local unit tests on their code as an extra verification layer before integrating. A 'CI' service detects commits to the shared repository, and automatically builds and runs unit tests on the new code changes to immediately surface any functional or integration errors.

#### 'ContinuousIntegration' techniques used in the project -
1. Using Jenkins - Login to Jenkins and setup a pipeline project with source code from "[online-bank](https://github.com/ravikalla/online-bank)" (Eg: [Jenkinsfile](https://github.com/ravikalla/online-bank/blob/master/Jenkinsfile))
2. Using Dockerhub - It is a SaaS(SoftwareAsAService) solution, after every code checkin code in Github, application is automatically build by Dockerhub and the corresponding Docker Image is stored in it for free (for open source projects). See the Docker builds for 'online-bank' in "[Dockerhub](https://hub.docker.com/r/ravikalla/online-bank/builds/)". Check for the Docker code in [Dockerfile](https://github.com/ravikalla/online-bank/blob/master/Dockerfile)[![Docker Stars](https://img.shields.io/docker/stars/ravikalla/online-bank.svg)](https://hub.docker.com/r/ravikalla/online-bank/)
3. Using Travis CI - This is also a SaaS solution. It does freestyle build as per the configuration in "[.travis.yml](https://github.com/ravikalla/online-bank/blob/master/.travis.yml)" file and confirm if the application build is pass or fail. [![Build Status](https://travis-ci.org/ravikalla/online-bank.svg?branch=master)](https://travis-ci.org/ravikalla/online-bank)

In all the above 3 CI techniques, BDD Tests were set to run before build starts.

#### Other code quality tools used -
1. Codacity - [![Codacy Badge](https://api.codacy.com/project/badge/Grade/0c86bf7890ad417da8f08843204e8597)](https://www.codacy.com/app/ravikalla/online-bank?utm_source=github.com&amp;utm_medium=referral&amp;utm_content=ravikalla/online-bank&amp;utm_campaign=Badge_Grade)
2. CodeCov - [![Code Coverage](https://codecov.io/github/ravikalla/online-bank/coverage.svg)](https://codecov.io/gh/ravikalla/online-bank)
3. CodeClimate - [![Issue Count](https://codeclimate.com/github/ravikalla/online-bank/badges/issue_count.svg)](https://codeclimate.com/github/ravikalla/online-bank)

## Anyone can deploy the application online -
[Docker Playground](https://labs.play-with-docker.com) is a free IaaS(InfrastructureAsAService) platform where you can freely create many virtual machines easily. It is very simple to use as the console can be accessed from the browser. Each virtual machine supports Docker and Git by default.
* Login to "[Docker Playground](https://labs.play-with-docker.com)"
![Docker Playground](https://github.com/ravikalla/images/blob/master/online-bank/1.png)
* Click on "Add New Instance" button to create a new VirtualMachine. You will see a linux console on the right hand side of the window.
![Add new instance button](https://github.com/ravikalla/images/blob/master/online-bank/2.png)
* In the console, you can start the "Online Bank" application by executing below commands
* Start "MySQL" database
```
docker run --detach --name=bankmysql --env="MYSQL_ROOT_PASSWORD=root" -p 3306:3306 mysql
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
docker run --detach -p 8080:8080 --link bankmysql:localhost -t ravikalla/online-bank:latest
```
![Start the application](https://github.com/ravikalla/images/blob/master/online-bank/6.png)
* Notice that the link of port 8080 is enabled at the top of the page as the application started in previous step.
![See 8080 port enabled ](https://github.com/ravikalla/images/blob/master/online-bank/7.png)
* Click 8080 link in above screen to open the application -
![Open the application](https://github.com/ravikalla/images/blob/master/online-bank/8.png)
* Login with the default credentials "Admin/password" in above screen
* You will log into the application home screen -
![Open the application](https://github.com/ravikalla/images/blob/master/online-bank/8.png)

#### Congrats! Your application is up and running.