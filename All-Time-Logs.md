## Time Log 

## Iteration #1 Planning

 
| Planning        | Assignment                                             | Dependency | Status   | Estimated time (minutes)  | Actual time (minutes) |
| ------------------ | -------------------------------------------------------| ---------- | -------: | ------------------------: | --------------------: |
| 1 - Planning        | Vision Document                  |            | Finished | 60 | 60
| 1.1 - Planning        | Project Plan                  |            | Finished | 60                          | 60                     |
| 1.2 - Planning        | Timelog                 |            | Finished | 20 | 20
|                    |                                                        |            |          | Total time      | 90 minutes    


## Iteration #2 Analysis & Design
 
| Analysis & Design        | Assignment                                             | Dependency | Status   | Estimated time (minutes)  | Actual time (minutes) |
| ------------------ | -------------------------------------------------------| ---------- | -------: | ------------------------: | --------------------: |
| 1. - Analysis         | Identify use cases to implement for a full system                  |            | Finished | 5 | 5
| 1.1 - Analysis         | Create use case diagram                  |    1        | Finished | 10                          | 10  
| 1.2 - Analysis         | Detailded Use Case descriptions for View Book                  |   1         | Finished | 15                          | 60
| 1.2 - Analysis         | Detailded Use Case descriptions for View List Book                 |   1         | Finished | 20                          | 20     
| 1.2 - Analysis         | Detailded Use Case descriptions for Delete Book                  |   1         | Finished | 20                          | 20     
| 1.2 - Analysis         | Detailded Use Case descriptions for  Edit Book                   |   1         | Finished | 20                          | 20     
| 1.2 - Analysis         | Detailded Use Case descriptions for Add Book                  |   1         | Finished | 20                          | 20     
| 1.3 - Analysis         | Create Activity digrams for View Book                  |    1        | Finished | 45                          | 50    
| 1.3 - Analysis         | Create Activity digrams for View list of Books                  |    1        | Finished | 30                          | 30    
| 1.3 - Analysis         | Create Activity digrams for Delete Book                  |    1        | Finished | 30                          | 30    
| 1.3 - Analysis         | Create Activity digrams for   Edit Book           |    1        | Finished | 30                          | 30    
| 1.3 - Analysis         | Create Activity digrams for Add Book                  |    1        | Finished | 30                          | 30    
| 2. - Design         | Create Sequence Diagram for View Book                  |    1, 1.1, 1.2, 1.3        | Finished | 50                          | 180  
| 2. - Design         | Create Sequence Diagram for View List Book                  |    1, 1.1, 1.2, 1.3        | Finished | 120                          | 60  
| 2.1 - Design         | Create Sequence Diagram for Delete Book                  |    1, 1.1, 1.2, 1.3         | Finished | 60                          | 120                            |                     |                          |                    |
| 2.2 - Design         | Create Sequence Diagram for Edit Book                  |    1, 1.1, 1.2, 1.3         | Finished | 120                          | 120                           |                     |                          |                    |
| 2.3 - Design         | Create Sequence Diagram for Add Book                  |      1, 1.1, 1.2, 1.3       | Finished | 120                          | 100                            |                     |                          |                    |
|                   |
|                    |                                                        |            |          | Total time      | 885 minutes    

## Iteration #3 Implementation
 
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

## Iteration #4 Testing
 
| Testing        | Assignment                                             | Dependency | Status   | Estimated time (minutes)  | Actual time (minutes) |
| ------------------ | -------------------------------------------------------| ---------- | -------: | ------------------------: | --------------------: |
| 1. - Testing        | Create Test Plan                 |       Iteration #2 , #3     | Finished | 60 | 120
|                   |
| 1.1 - Testing        | Manual test cases for List Books                 |       1     | Finished | 60 | 80
| 1.2 - Testing        | Manual test cases for Delete Books                 |       1     | Finished | 60 | 30
| 1.3 - Testing        | Manual test cases for Edit Books                 |       1     | Finished | 30 | 30
| 1.4 - Testing        | Manual test cases for Add Books                 |       1     | Finished | 25 | 20
| 2 - Testing        | Create Unit Tests for getBooks() Requirement 5             |       1     | Finished | 60 | 60
| 2.1 - Testing        | Create Unit Tests for turnBookObjectToXml() Requirement 6             |       1     | Finished | 60 | 50
| 3. - Testing        | Test your API method GetBooksResources response to system            |       1     | Finished | 120 | 100
| 3.1 - Testing        | Test your API method GetBookResources response to system            |       1     | Finished | 30 | 30
| 3.2 - Testing        | Test your API method EditBookResources response to system            |       1     | Finished | 30 | 30
| 3.3 - Testing        | Test your API method AddBookResources response to system            |       1     | Finished | 30 | 30
| 3.4 - Testing        | Test your API method RemoveBookResources response to system            |       1     | Finished | 30 | 30
|                    |                                                        |            |          | Total time      | 610 minutes    


## Total time in project
| Time (minuets)              | 
| ----------------- | 
| 3326 | 
