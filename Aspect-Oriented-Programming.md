Aspect Oriented Programming is one of the features that Spring provides , also it is a model of programming itself. Before moving into the concept of AOP it is important to understand what problems are solved by AOP. If we look at Functional programming in programming languages like C , you think about a problem and break it down into functions. The particular function can talk with other functions as illustrated in the figure -1 

![](https://github.com/dineshnamal/spring3xExamples/blob/master/images/AOP.png)

The problem in the functional programming if the design become too complex this graph become a one with more functions , inter dependencies become messy. 

In lot of situations you have cross cutting concerns. Cross cutting concern means Objects concern different other objects in the business domain. Some functionality not part of the problem domain but infrastructure , security , transaction. 
* Security
* Transaction 
* Logging   
  
In Object Oriented programming not think about functions but think about entities. Can define encapsulated entities , can design more cleaner design with separations of concern.  

![](https://github.com/dineshnamal/spring3xExamples/blob/master/images/OOP.png)

As appear in the figure -3 lets consider how to Handle common methods like Logging , security across different entities. 
 
![](https://github.com/dineshnamal/spring3xExamples/blob/master/images/LogMsg.png)

It is required to implement LogMessage in all the entities which needs to print Logging message. One solution would be separate the common method and call the method whenever required by whatever entity in the project. As illustrated in the figure-4 have a selerate Logger class ,if A , B , C entities needs to print call LogMessage via Logger Object reference.
 ![](https://github.com/dineshnamal/spring3xExamples/blob/master/images/Logger.png). The solution is acceptable but there are few problems. 

1.Too many relationships to cross cutting objects. (Objects that concerns different other objects in the domain)
 If needs to draw a diagram which objects use Log Message depending on how they are connected with other objects , it will be most likely most connected object is not the business object but the common funtionalities like LogMessage()

2. Code still required to do in all methods. Have removed the method but the unable to remove the method call 

3. Cannot all be changed at once. If need to change some methods calling different log method has to apply changes in all required entities. 

To Solve these problems can use Aspect Oriented Programming.Instead of creating a new Logging Class , create a Logging Aspect. Login Aspect is similar to special class. 

![](https://github.com/dineshnamal/spring3xExamples/blob/master/images/Aspects.png)
The Aspect will not be referenced in the code , in A , B , C entities. Instead define a Aspect configurations which objects , methods should Aspect appears. One Aspect can be applied to lots of methods in different classes. 


**Wrapping Aspects around methods** 

Can configure Aspects before , after execution of target methods. Two main steps in AOP
1. Write Aspects
2. Configure where the aspects apply

