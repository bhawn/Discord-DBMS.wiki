# **Pre-discord Implementation**
#### Introduction
The overall purpose of this project is to implement the core functions of a simple database management system (DBMS) and test its functionality with real data. The DBMS we will be using is a c++ implementation of SQL and it will be based on relational algebra. The grammar for the data manipulation language is given to us in the project specification. The data we will use is the Texas A&M University(TAMU) class schedule. The project is split up into two main phases. Phase One implements the DBMS and parses commands and queries into an abstract syntax tree using the parser generator, ANTLR 4. It also designs the interplay between the DBMS and the host language and implements the functionality using Test-Driven Design. Phase Two implements the database engine to actually carry out the commands and queries by traversing the abstract syntax tree sent to it from the parser and evaluating the nodes. 

#### Restrictions and Limitations 
We are limited to the 2017 TAMU class schedule which is given to us in a file called Class Schedule Fall 2017.csv. Because of the time frame of this project, we based our DBMS on relational algebra. While this causes the implementation effort of the DBMS to stay manageable, the downside is that queries tend to be more verbose and maybe a bit harder to
construct than, say, with "real" SQL.

#### Approach  
The project is divided into simple parts. First the shell and command file reader which will read in commands either from the user or from a file and feed them into the parser. The parser will then interpret the string into a syntax tree. The syntax tree will be read by the visitor which will call the command engine based on what it interprets the command to be. The command engine will perform modifications on a local copy of the database. The last part will be testing the functionality of our DBMS. The ER diagrams and relation schema for the DB engine is shown below. We used agile methodology to keep track of our progress and also used test-driven development where we would add tests and modify the code to make that test pass and repeat the process. The graph of projected and actual burn-down rate is shown below.
##### Relation Schema
![](https://github.tamu.edu/storage/user/3105/files/d2bc875a-5f5f-11e7-8aae-1fb2a2a7b78a)
##### ER Diagram
![](https://github.tamu.edu/storage/user/3105/files/0f41e9de-5f62-11e7-9164-402bb70b06cd)
##### Burn-Down Rate Graph
![](https://github.tamu.edu/storage/user/3105/files/7f5df848-5f7b-11e7-8669-0094f0ed36b2)                                                                             

#### Sample Runs  
Screenshots of the output of our program are given below. The screenshots do not show the whole database because of long they are. The screenshots show that our program worked an d the database was modified.

![image](https://github.tamu.edu/storage/user/3175/files/bdc733b4-601c-11e7-87a9-fdc73e9ef883)
![image](https://github.tamu.edu/storage/user/3175/files/c7b61fd4-601c-11e7-962b-9fea2e6b457a)
![image](https://github.tamu.edu/storage/user/3175/files/d3eaa37e-601c-11e7-93c7-2d782224ed4e)
![image](https://github.tamu.edu/storage/user/3175/files/d78b4c22-601c-11e7-846f-5508301f167c)
![image](https://github.tamu.edu/storage/user/3175/files/db99c8ac-601c-11e7-8f0d-931a59da2597)



#### Results and Analysis   
Our project met every part of the specification and the bonus. We are able to run every query possible and it is not to slow. One possible bottleneck of speed is how we chose to evaluate conditions. Our approach increases in complexity as the query does which is not optimal but one that worked correctly in the end.
Two queries our DBMS loaded with the real data can answer but howdy.tamu.edu cannot is list all non-full classes from a department and list courses at a specific location. An example of these are shown below.                                                                                                     
csen <- ((select (subj == "CSCE") course) & (select (rem >= 0) enrollment));                                                                                                                       
loc <- select (location == "HRBB 113") time;

#### Conclusions 
We were able to implement a working simple database management system that was able to correctly take in the TAMU class schedule data for Fall 2017 and create databases based on relations and modify the databases when commands are inserted. Our program followed all the requirements and specification given to us because we learned to use test-driven development to make sure our program met all of the many project demands. We also learned how much the agile methodology helped us effectively communicate between each other and helped us in planning what we all need to do individually and as a team. We improved our knowledge of how databases work and we feel confident enough to do further work in this field. 

#### Future Research 
We can extend our program to multiple semesters and years instead of only Fall 2017. We can also expand our program to different schools instead of only TAMU. We can improve our program even further by supporting concurrent use of a database, adding network sockets, and having secure login. While it was not required or specified for this project, we can also make a GUI for this project so that the program can be more easily used. We could also implement web sockets and multi-threaded features as discussed in the initial design. Also a better approach to conditions could be taken.

#### Instructions  
 In the README

#### Source Code  
Code was submitted on CSNET and can also be found on github.
 

#### Bibliography
http://proquest.safaribooksonline.com/9781941222621 
https://groups.google.com/forum/#!searchin/antlr-discussion/c$2B$2B$20visitor|sort:date/antlr-discussion/nb-fnmsvekU/Cd6vNUx9AgAJ
https://groups.google.com/forum/#!searchin/antlr-discussion/any|sort:date/antlr-discussion/LHHgOLvXza0/IG5mOUaxAgAJ
https://github.com/antlr/antlr4/blob/master/doc/cpp-target.md
http://www.antlr.org/api/Java/org/antlr/v4/runtime/tree/ParseTreeVisitor.html
http://students.cse.tamu.edu/dxiao/csce315summer17/ANTLR/
http://www.antlr.org/api/Java/org/antlr/v4/runtime/tree/AbstractParseTreeVisitor.html#defaultResult()                                                                                                                                                                                                                                                                             
                                                                                 


