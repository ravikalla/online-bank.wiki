Welcome to the online-bank wiki!

Application features -
1. Money deposit and withdrawal
2. Transfer money between our own Savings and Checkings account
3. Transfer money to someone else
4. Schedule an appointment

Technical Features -
1. Entire application is written in "[SpringBoot](https://projects.spring.io/spring-boot/)"
2. UI is developed with "[Thymeleaf](https://springframework.guru/spring-boot-web-application-part-2-using-thymeleaf/)"
3. Most of the functionalities(like Deposit, Withdraw, Transfer, BookAppointment etc..) are exposed as "[Spring RESTful Web Services](https://spring.io/guides/gs/rest-service/)" - (Eg: [AccountController.java](https://github.com/ravikalla/online-bank/blob/master/src/main/java/in/ravikalla/cloudBank/controller/AccountController.java#L67))
4. Behavior Driven Development(BDD) is supported with "[Cucumber](https://cucumber.io)"() - (Eg: [DepositFeature](https://github.com/ravikalla/online-bank/blob/master/src/test/resources/features/CheckingsAccountActivities.feature#L4), [DepositStepDefinition](https://github.com/ravikalla/online-bank/blob/master/src/test/java/in/ravikalla/cloudBank/stepdef/DepositCheckCheckAccStep.java#L92))
5. Inorder to replicate external webservice calls while testing, "[Hoverfly](https://hoverfly.io)" is used to virtualize the REST webservices - (Eg: [BDDTest.java](https://github.com/ravikalla/online-bank/blob/master/src/test/java/in/ravikalla/cloudBank/BDDTest.java#L55))