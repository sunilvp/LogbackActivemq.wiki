Welcome to the LogbackActivemq wiki!  

In this sample workspace i am integrating the Logback and the activemq together .  
First steps for Logback configuration:  
* First logback.xml should be present in the class path. In idea to add the file to class path , place the file in a folder and right click on the folder and execute mark directory as source root. 
* Then we need the SLF4j jar and the logback basic jar for it working and add this to additional jars.  
`slf4j.jar logback-access/classic/core` jars are required. 
* Then in any file you can start using the logger and execute loggers.  
 
For Active Mq and jms :  
* add `javax.jms.jar and activemq-all.jar` into library.  
* And logback will use the jndi.properties to get the details so by default getContext() by default will pick from local propertied jndi file . so even this has to be in classpath.  


