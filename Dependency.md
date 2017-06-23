# Dependency

One of the best features of maven is the Dependency Management .  While dealing with a maven multi-module project that contains hundreds of modules/sub-projects it becomes a very tedious task  to manage and control such scenarios . Hence dependency management helps to deal with such situation . 

## Dependency Used
###  Service Dependency
* Service Dependency should be added to the pom.xml of the web_ui project

### appops-inra-web Dependency
* appops-infra-web dependency starts the web server using tomcat7 plugin 

### appops-infra-core Dependency 
* appops-infra-core consists of all the annotations 

### appops-infra-scanner Dependency 
* appops-infra-scanner dependency  returns a set of classes or interfaces annotated with a particular annotation

### appops-infra-appserver Dependency
* appops-infra-appserver dependency interacts with database .

### appops-infra-tsgenerator Dependency
* appops-infra-tsgenerator generates typeScript code for all the @service , @JStype annotations  




