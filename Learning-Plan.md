![2019-10-23-image-3-webp](https://github.com/user-attachments/assets/7c7b0131-ac61-4521-8494-6743b2ed83d3)

# Design process in action:

ERD => [Schema](https://en.wikipedia.org/wiki/Database_schema) => DDL SQL Scripts AKA the database skeleton that will hold data later

### Actions on the data AKA WRITE / READ:

**DML as:**

* WRITE: 
  - insert
  - update
  - delete
* READ
  - select

***

Open lessons by order, then check the added links to start on.

[Check the references section](https://github.com/muhamed-hassan/foundation_relational_dbms/wiki#references) to get more information about the required topics.

Happy learning 😉

***

### Lessons:

* Lesson 1
  - [Overview](https://en.wikipedia.org/wiki/Relational_database)
    - What is [data](https://en.wikipedia.org/wiki/Data_(computer_science))?
    - [List of Unicode characters](https://en.wikipedia.org/wiki/List_of_Unicode_characters)
    - [Tutorial 1](https://en.wikibooks.org/wiki/Database_Design/Printable_version#Fundamental_Concepts)
    - [Tutorial 2](https://en.wikipedia.org/wiki/Database#Terminology_and_overview)
    - [Tutorial 3](https://en.wikipedia.org/wiki/Database#History)
    - [Tutorial 4](https://en.wikipedia.org/wiki/Database#Database_management_system)
    - [Tutorial 5](https://en.wikipedia.org/wiki/Database#Application)

* Lesson 2
  - What is a relational database?
    - [Tutorial 1](https://en.wikipedia.org/wiki/Relational_database#History)
    - [Tutorial 2](https://en.wikipedia.org/wiki/Relational_database#Relational_model)
    - [Tutorial 3](https://en.wikipedia.org/wiki/Relational_database#Keys)
    - [Tutorial 4](https://en.wikipedia.org/wiki/Relational_database#Terminology)
    - [Tutorial 5](https://en.wikipedia.org/wiki/Relational_database#Relations_or_tables)
    - [Tutorial 6](https://en.wikipedia.org/wiki/Relational_database#Relational_operations)
    - [Tutorial 7](https://en.wikipedia.org/wiki/Relational_database#RDBMS)

* Lesson 3
  - [ERD](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model) => Entity Relational Diagram
    - [The Relational Data Model](https://en.wikibooks.org/wiki/Database_Design/Printable_version#The_Relational_Data_Model)
      - **`Study the entire chapter`**
      - ![image](https://user-images.githubusercontent.com/17825804/233823196-4e38271a-e60c-41c8-bd3f-9a8fcfb3d5ad.png)
    - [The Entity Relationship Data Model](https://en.wikibooks.org/wiki/Database_Design/Printable_version#The_Entity_Relationship_Data_Model)
      - **`Study the entire chapter`**
      - ![image](https://user-images.githubusercontent.com/17825804/233823241-1f4a7265-7785-45ed-b8d7-b706aa1d1478.png)
    - [Integrity Rules and Constraints](https://en.wikibooks.org/wiki/Database_Design/Printable_version#Integrity_Rules_and_Constraints)
      - **`Study the highlighted points in red`**
      - ![image](https://user-images.githubusercontent.com/17825804/233823546-839cb23b-b986-496d-96c2-a5335dbf5cc8.png)
    - [ER Modeling](https://en.wikibooks.org/wiki/Database_Design/Printable_version#ER_Modeling)
      - **`Study the entire chapter`**
      - ![image](https://user-images.githubusercontent.com/17825804/233823711-a3942548-3921-4d54-a05f-02bb03738d5d.png)
      - Examples:
        - [University Registration Data Model](https://en.wikibooks.org/wiki/Database_Design/Printable_version#University_Registration_Data_Model_Example)
          - **`Study the entire chapter`**
          - ![image](https://user-images.githubusercontent.com/17825804/233823875-7855d745-611b-41e6-a83c-eaba9f1a58dc.png)
        - [ERD of a university](https://github.com/muhamed-hassan/foundation_relational_dbms/wiki/ERD-of-a-university)
          - Taken example from [**Fundamentals of Database Systems**](https://github.com/muhamed-hassan/foundation_relational_dbms/files/11302982/Fundamentals.of.Database.Systems.pdf) book
          - Page 123 to 125
      - [Exercises](https://en.wikibooks.org/wiki/Database_Design/Printable_version#Sample_ERD_Exercises)
        - **`Study the entire chapter`**
        - ![image](https://user-images.githubusercontent.com/17825804/233823913-1ca25b01-4cb8-4013-b0fc-80ff91bf0528.png)
    - [ERD mapping to schema](https://en.wikipedia.org/wiki/Conceptual_schema)
      - [Mapping to schema of a company](https://github.com/muhamed-hassan/foundation_relational_dbms/wiki/Mapping-to-schema-of-a-company)
        - Taken example from [**Fundamentals of Database Systems**](https://github.com/muhamed-hassan/foundation_relational_dbms/files/11302982/Fundamentals.of.Database.Systems.pdf) book
        - Page 321 to 327

* Lesson 4
  - [SQL](https://en.wikipedia.org/wiki/SQL)
    - [Schema translation into SQL scripts AKA `Database Skeleton` using DDL](https://en.wikipedia.org/wiki/Data_definition_language)
      - [**MySQL** Data Types](https://github.com/muhamed-hassan/foundation_relational_dbms/wiki/MySQL-Data-Types)
      - [SQL Lab with Solution](https://en.wikibooks.org/wiki/Database_Design/Orders_and_Data)
      - [DDL Examples](https://en.wikibooks.org/wiki/Database_Design/Printable_version#Part_1_%E2%80%93_DDL)
    - [Data manipulation language](https://en.wikipedia.org/wiki/Data_manipulation_language)
      - [Overview over DML](https://en.wikibooks.org/wiki/Database_Design/Printable_version#SQL_Data_Manipulation_Language)   
      - [INSERT INTO Statement](https://www.w3schools.com/sql/sql_insert.asp)   
      - [UPDATE Statement](https://www.w3schools.com/sql/sql_update.asp)   
      - [DELETE Statement](https://www.w3schools.com/sql/sql_delete.asp)   
      - Queries    
        - [SELECT Statement](https://en.wikibooks.org/wiki/Database_Design/Printable_version#SELECT_Statement)
          - Required form on this level:
            ```
              SELECT item(s)
              FROM  table(s)
              WHERE  predicate
              ORDER BY fields
            ```
        - [Joins](https://www.w3schools.com/sql/sql_join.asp)
          - [INNER JOIN](https://www.w3schools.com/sql/sql_join_inner.asp)
          - [LEFT JOIN](https://www.w3schools.com/sql/sql_join_left.asp)
          - [RIGHT JOIN](https://www.w3schools.com/sql/sql_join_right.asp)
          - [FULL OUTER JOIN](https://www.w3schools.com/sql/sql_join_full.asp)
      - [Exercises](https://en.wikibooks.org/wiki/Database_Design/Printable_version#Part_2_%E2%80%93_Create_the_Following_SQL_Statements)

* Lesson 5
  - DDL
    - [Mapping to schema of a company](https://github.com/muhamed-hassan/foundation_relational_dbms/wiki/Mapping-to-schema-of-a-company)
    - [SQL Script](https://github.com/muhamed-hassan/foundation_relational_dbms/blob/master/scripts/ddl.sql)
  - DML
    - [SQL Script](https://github.com/muhamed-hassan/foundation_relational_dbms/blob/master/scripts/dml.sql)
      - [SELECT query](https://github.com/muhamed-hassan/foundation_relational_dbms/blob/master/scripts/select-query.png) 

![R1180068-1024x768](https://github.com/user-attachments/assets/24a3ce66-f4d8-4222-8e83-83151ad5ee86)

