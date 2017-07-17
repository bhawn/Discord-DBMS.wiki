# **Pre-Discord Implementation**

##6/20/17
### 3:50-4:05
Assigned Fayyaz Scrum Master. We just got the project today so we did not do anything yesterday. Today, everyone will read the whole project specification and discuss and assign sections of design document and project to members.
##6/21/17
###3:50-4:05
Yesterday, we discussed the project and assigned sections and today we will work on our own parts of the design document that we have to do. No obstacles yet.
## 06/22/17(1st weekly meeting) and also scrum meeting
### 2:10-2:45
We each were doing our own part but realized and discussed the benefits and risk of our initial design. Fully fleshed out the design and modified parts as necessary. Major changes included combining Parser and Listener, separating the DB reader/writer and Command Engine, and adding the local instance of the database. A group understanding was reached on the parts of the project. The development document will be finished today.
## 06/23/17
### 2:40-2:55 
We were supposed to finish the design document yesterday but were not able to due to the many changes we made to the design. We also realized we need to talk about the relationships and schema in the document which we did not do. The design document should be completed and turned in by today. We also made sure what section everyone had to code. (For example, if your doing parser section, get well versed with ANTLR4)
##6/25/17
### 1:10-1:25
Everyone had a clear idea on how to work on their section of the project. We decided to work individually on our own sections of the project. Some problems we found were on how to compile ANTLR4 but we fixed that right away.
##6/26/17
###2:10-2:25
We have continued to code individual parts and have faced no problems since yesterday. Today, Micheal will finish up the parser section and upload it on github and I(Fayyaz) will finish file/shell reader.
##6/27/17
###2:30-2:45
The parser section of the code and file reader was done yesterday. We have had troubles compiling the c++ code with the parser.We decided to modify our command engine by implementing a Table class and change the Listener to a Visitor. We also decided to treat every expression as a table to simplify the visitor implementation. For example, a & condition would evaluate two table for each expression and then determine the overlap of the tables.  We also found out that the specifications for the assignment have been updated and figured out what changes need to be made. We learned that we need to change the ER diagram, relations, and schemata on our design document. Today we will be fixing some of these problems and continue to work on our individual parts.
##6/28/17
###3:30-3:45
Yesterday, we could not figure out how to compile c++ code with the antlr part and we thought about switching all of our code to Java. We did not end up having to do that because we figured out a way to compile it successfully. The file reader was not very efficient so it was decided to modify it just a little bit. We also realized we need the program to recognize invalid strings. We will continue to work on the sections given to us while providing support to each other.
##6/29/17 (2nd Weekly Meeting)
###3:00-3:30 
We have faced no obstacles since yesterday. Today, we will finish up the rest of the commands and start working on the six operations of relational algebra and finish it so we can turn in the engine code tomorrow and start working on the visitor which has not been started yet. We also decided meeting times for the weekend to where we can test our program(unit test) and start our report.                                                           
##6/30/17
###2:00-2:15
We were not able to finish all of the engine and we have no really faced any difficulty since yesterday. Today we will complete the engine code and  debug our engine and fix any problems. We will also turn our database engine code before midnight.
##7/2/17
###3:00-3:15
Since our last meeting, we have faced no problems since we just turned in our engine. Ben has already started on the visitor. Today we will finish coding the visitor. We will generate db files from the csv file(TAMU Schedule) in our program. We will also set our program up to recognize incorrect commands. We will then start unit testing. We will get half the team to work on the unit testing while the other half starts working on the final report, post production notes, and the powerpoint. We will then turn in our assignment and be ready for the PowerPoint for tomorrow.
##Backlog
####Not Started


####In Progress


####Completed                     
Fayyaz:                                                                                              
Design Document:Low Level Section:Shell/File Interpreter and DB Interpreter
Coding File Interpreter

Micheal:                                                                                                                            
Design Document:Low Level Section: Tree Interpreter(Visitor) and Parser
Coding Parser

Ben:                                                                                                                                  
Design Document:Low Level Section: Command Engine

Ryan:                                                                                                                            
Design Document:Low Level Section: Command Engine

Fayyaz:                                                                                              
Coding DB Interpreter                                                                                                                           
 

Ben:                                                                                                                                  
Coding Command Engine

Ryan:                                                                                                                            Coding Command Engine

Ben/Micheal:
Coding Tree Interpreter(Visitor)

Team:                                                                                                       
DB and Engine Testing


