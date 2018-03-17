## Iteration 3 - Implementation

## Resources
| Name              | Role                       | Experience                                      |
| ----------------- | -------------------------- | ------------------------------------------------|
| Carl Ejnarsson | Programmer, Project Manager, tester, testdesigner | 1 year of programming |


## Tools
| Name              | Role                       | notes                                     |
| ----------------- | -------------------------- | ------------------------------------------------|
| VS CODE | code editor | no notes |
| Vagrant | virtual machine | no notes |
| Browser | view client | no notes |

## Dependency 
| Iteration             | info                      | note                                      |
| ----------------- | -------------------------- | ------------------------------------------------|
| iteration #1 | plan for these iteration  | no notes
| iteration #2 | identifyed use cases  | no notes
| iteration #2 | Sequence diagrams  | sequence diagrams for edit/add book did´t meet the actuall implementation


## Goals for this iteration
| Iteration             | Goal                       |Status                                      |
| ----------------- | -------------------------- | ------------------------------------------------|
| Iteration #3 | Implement View Book List UseCase 1  |  fulfilled
| Iteration #3 | Implement Delete Book UseCase 3   |  fulfilled
| Iteration #3 | Implement Edit Book UseCase 4  | fulfilled
| Iteration #3 | Implement Add Book UseCase 5 | fulfilled

## Time Log 

## Implementation
 
| Analysis & Design        | Assignment                                             | Dependency | Status   | Estimated time (minutes)  | Actual time (minutes) |
| ------------------ | -------------------------------------------------------| ---------- | -------: | ------------------------: | --------------------: |
| 1. - Implementation        | Implement View Book List                 |       Sequence Diagram View Book List     | Finished | 60 | 31
| 1.1 - Implement View Book List       | Implement getBooks()                 |            | Finished | 20 | 10
| 1.2 - Implement View Book List        | read the XML-file LibraryDAO.readxmlfile                |            | Finished | 20 | 20
| 1.3 - Implement View Book List        | Convert it to JSON                 |            | Finished | 1 | 1
| 2. - Implementation        | Implement Delete Book                     |    1  ,  Sequence Diagram Delete Book List      | Finished | 50   | 80
| 2.1 - Implement Delete Book        | findID()                    |    1       | Finished | 10                          | 10                         | 10  
| 2.2 - Implement Delete Book        | libraryDAO.writeXML-file ()                    |    1       | Finished | 10                          | 10                         | 10  
| 2.3 - Implement Delete Book        | keepXMLStructor ()                    |    1       | Finished | 10                          | 60                         | 10  
| 3 - Implementation         |Implement Edit Delete Book                  |    1  ,  Sequence Diagram Edit Book       | Finished | 80                          | 800
| 4 - Implementation        | Implement Add Book                 |    1  ,  Sequence Diagram add Book         | Finished | 800                          | 700     
|                   |
|                    |                                                        |            |          | Total time      | 1611 minutes    

## Other

 
| Other        | Assignment                                             | Dependency | Status   | Estimated time (minutes)  | Actual time (minutes) |
| ------------------ | -------------------------------------------------------| ---------- | -------: | ------------------------: | --------------------: |
| 2 - Implementation        | Write short reflections                 |            | Finished | 20 | 20
|                    |                                                        |            |          | Total time      | 20 minutes    

## Reflection & Evaluation for this Iteration
The goals for this iterations are met and completed. I highly over estimated my programming skills and understanding of this system. The sequence diagrams worked out well for View list of books and delete book. But for the other use cases the design was totally wrong. I had no taught on stuff like to get the highest ID to be able to add the book in the correct order in the book list. And to convert the object i got to XML again. That was i big miss in my analyze and planning. And it punished the whole time plan for this iteration, but i made a choose to keep working on the iteration instead of moving on because this is such a crucial part of the system. Without the implemented use cases the next iteration “testing” feels kind of useless.

## To Next Iteration 
Be specific in the test plan, analyze as much as possible HOW to test. estimate much time. 

