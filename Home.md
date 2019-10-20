**Welcome to the CSCE-315(909) wiki for Sebastian T., Sahil P., Sherley T., Travis D.**

**Development Log**
**Project 1 - Phase 2**

- Friday, September 27th (Group Meeting):  
  - Set-up IntelliJ IDE and Antlr4 library/plugin  
  - Created Rules.g4 to hold parsing instructions  
    - Wrote the basic parse tree grammar for batches 1-5  

- Sunday, September 29th:  
  - Created main method to open and read-in text file, and then pass it to the antlr4 parser  
  - Created MyRulesBaseListener.java class to listen to Antlr4 grammar events  
  - Began brainstorming/development on database data structures and methods  

- Tuesday, October 1st:  
  - Updated Rules.g4  
    - Fixed rules using optional listings (syntax errors)  
    - Fixed problems with lexer token recognizing the incorrect tokens  

- Wednesday, October 2nd:  
  - Created Table class to store table information  
    - Implemented basic get/set methods to access Table data structures  
    - Implemented method to handle addition entries  
  - Updated Rules.g4  
    - Fixed conditional grammar rules to not self-reference infinitely  
  - Updated MyRulesBaseListener.java  
    - Implemented Create command listener to handle creation of tables  

- Thursday, October 3rd  
  - Updated Table.java  
    - Created Printer method to output table information  
    - Implemented method to handle addition primary keys  
    - Updated addition of entries to account for matching of primary keys and inability to provide a primary key  
  - Updated MyRulesBaseListener.java  
    - Implemented Show command listener to handle output of table information  
    - Implemented Insert command listener to handle insertion of table entries  
    - Updated Create command listener to add primary keys to tables  
    - Created method to recognize input Strings as different datatypes  
    - Created method to conditionally filter a table based on string input  
  - Updated Rules.g4  
    - Updated conditional rules to handle parenthesis  

- Friday, October 4th  
  - Updated MyRulesBaseListener.java  
    - Created method to collapse a ParseText Tree into a list of strings  
    - Created method to get parse Table expressions and return a manipulated Table  
    - Implemented Exit Command to stop parsing SQL input  
    - Implemented method to project a new Table form another based on column name input  
    - Updated table filtering method to accept Boolean conditionals  
    - Implemented method to find the differing entries between two tables  
    - Implemented method to join the entries of two different tables  
  - Updated Table.java
    - Created constructor method to deep-copy another Table object  
    - Allowed table to know it's own name (Added get/set methods and changed deep Copy constructor to copy name)  
    - Reformatted output in table printing method  
  - Updated Rules.g4  
    - Fixed selection rule to only allow one (though possibly compound) condition  
  - Updated Dbms.java  
    - Added method to save (and save&close) Tables into drive memory as .csv files  
    - Added method to load .csv files from drive memory into Table  

- Saturday, October 5th  
  - Commented Code  
  - Updated Dbms.java  
    - Rewrote saving method  
    - Rewrote loading method  

- Monday, October 7th  
  - Updated Table.java  
    - Added method to delete table entries  
    - Updated addition of entries to check if entries were of the datatype described by the column being added to  
  - Updated MyrRulesBaseListener.java  
    - Added functionality for negative integers  
    - Created method to create a table containing the combination of the entries of two other tables  
    - Fixed Insert command to allow insertion from table expressions  
    - Implemented Update command update the data of all entries matching a certain condition from string input  
    - Fixed projections also add primary keys to constructed table  
    - Fixed unions to allow different sized strings when joining similar columns (favoring the larger size)  
  - Updated Rules.g4  
    - Added negative integers to Integer token  
  - Updated Dbms.java  
    - Created method to delete tables  
    - Changed file input and output to be referenced locally to project location  

**Project 1 - Phase 3** 

- Friday, October 11th 
  - Began implementation of external JAR MovieParser.java 
  - Began implementation of JavaFX library 
  - Began development and design of GUI interface 
- Sunday, October 13th
  - Scrap MovieParser.java, use MovieParser.jar given by P.Taele (found in main directory)
  - Begin creating scene for GUI, finished scene's dependencies
  - Implemented basic MovieParser to parse small input
- Monday, October 14th
  - Finished SQL code for Query 3 and 4, in context of small input
- Wednesday, October 15th
  - Finalized GUI's outlook, with all dependencies finalized as well
  - Begin SQL code for Query 2 and 5, possibly need another table to track directors
- Thursday, October 16th
  - Changed SQL tables and table.java to accommodate the large dataset
  - Finalized SQL code for all queries
- Friday, October 17th
  - Cleaned up code and added comments where needed
  - Finalized the project as a whole
  - Done :)

    



  





