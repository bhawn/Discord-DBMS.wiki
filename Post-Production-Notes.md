# **Pre-discord Implementation**

### Changes to Design 
---------------------------
Our team discussed the benefits, risks and flaws of our initial design and decided to modify it. The major changes included combining Parser and Listener, separating the DB reader/writer and Command Engine, and adding the local instance of the database. The project specifications were also changed midway through the project so we had to modify our ER diagram, relations, and schemata. The manager described in the initial design was not fully implemented. This design was in anticipation of certain changes to the specification which we're not what was made.
### Difficulties  
--------------------------- 
We had a lot of difficulty in compiling the antlr4 parser with the c++ code and we were thinking about changing all of our code from c++ to Java. We were also having quite a problem with implementing the database commands. The structure of the Command Engine was not completely planned before we started coding it. We ended up wasting time changing the function calls to pointers and references when some of the test cases were failing, even though most of the unit tests would pass with test inputs. Another difficult was evaluating conditions. We were not exactly sure how to evaluate conditions at first but we were able to come up with a solution that fit well with the parser.


### Solutions
---------------------------
We eventually did get the program to compile without having to change the language. In order to make the database command engine and the program easier to implement, we decided to modify our command engine by implementing a Table class and also changed the Listener to a Visitor. To solve the condition puzzle, we decided to treat every expression as a table to simplify the visitor implementation. For example, a & condition would evaluate two table for each expression and then determine the overlap of the tables. This obviously was not a very efficient but it worked for us and made development simpler. 

### Lessons Learned
---------------------------
We learned that you must do an adequate amount of research and set up an proper design and schedule before actually trying to work on the project. We realized that in the real world, project specifications can keep changing and you have to design the project in a way that is adaptable. We also learned that your initial design will never be your final design because there will always be changes while you are actually working on the project. Having scrum meetings everyday helped us communicate between each other, gave us an understanding of what each one of us has to do on that day, and also helped solve our problems as soon as they occurred. This helped us finish the project as quickly and efficient as possible.

### Work Distribution
Ryan Berger - 25%                                                                                                                                                 
Benjamin Hawn- 25%                                                                                                                                                
Fayyaz Maredia- 25%                                                                                                                                                        
Micheal Peterson- 25%                                                                                                                                                                     