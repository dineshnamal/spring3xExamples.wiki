Aspect Oriented Programming is one of the features that Spring provides , also it is a model of programming itself. Before moving into the concept of AOP it is important to understand what problems are solved by AOP. If we look at Functional programming in programming languages like C , you think about a problem and break it down into functions. The particular function can talk with other functions as illustrated in the figure -1 

![](https://github.com/dineshnamal/spring3xExamples/blob/master/images/AOP.png)

The problem in the functional programming if the design become too complex this graph become a one with more functions , inter dependencies become messy. 
  
In Object Oriented programming not think about functions but think about entities. Can define encapsulated entities , can design more cleaner design with separations of concern.  

![](https://github.com/dineshnamal/spring3xExamples/blob/master/images/OOP.png)

As appear in the figure -3 lets consider how to Handle common methods like Logging , security across different entities. 
 
![](https://github.com/dineshnamal/spring3xExamples/blob/master/images/LogMsg.png)

It is required to implement LogMessage in all the entities which needs to print Logging message. One solution would be separate the common method and call the method whenever required by whatever entity in the project. As illustrated in the figure-4 have a selerate Logger class ,if A , B , C entities needs to print call LogMessage via Logger Object reference.
 ![](https://github.com/dineshnamal/spring3xExamples/blob/master/images/Logger.png). The solution is acceptable but there are few problems. 

1. If needs to draw a diagram which objects use Log Message depending on how they are connected with other objects , it will be most likely most connected object is not the business object but the common funtionalities like LogMessage()
