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
  - [What is a relational database?](https://en.wikipedia.org/wiki/Relational_database)
  - What is [data](https://en.wikipedia.org/wiki/Data_(computer_science))?
  - [List of Unicode characters](https://en.wikipedia.org/wiki/List_of_Unicode_characters)

* Lesson 2
  - Data modeling using [ERD](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model)
    - [The relational data model](https://en.wikipedia.org/wiki/Relational_model)
    - Integrity rules and constraints
      - [Referential integrity](https://en.wikipedia.org/wiki/Referential_integrity)
      - [Primary key](https://en.wikipedia.org/wiki/Primary_key) vs. [foreign key](https://en.wikipedia.org/wiki/Foreign_key)
    - ER modeling
      - Example:
        - [ERD of a university](https://github.com/muhamed-hassan/foundation_relational_dbms/wiki/ERD-of-a-university)
          - Taken example from [**Fundamentals of Database Systems**](https://github.com/muhamed-hassan/foundation_relational_dbms/files/11302982/Fundamentals.of.Database.Systems.pdf) book
          - Page 123 to 125      

* Lesson 3
    - [ERD mapping to schema](https://en.wikipedia.org/wiki/Conceptual_schema)
      - [Mapping to schema of a company](https://github.com/muhamed-hassan/foundation_relational_dbms/wiki/Mapping-to-schema-of-a-company)
        - Taken example from [**Fundamentals of database systems**](https://github.com/muhamed-hassan/foundation_relational_dbms/files/11302982/Fundamentals.of.Database.Systems.pdf) book
        - Page 321 to 327

* Lesson 4
  - [SQL](https://en.wikipedia.org/wiki/SQL)
    - [Schema translation into SQL scripts AKA `database skeleton` using DDL](https://en.wikipedia.org/wiki/Data_definition_language)
      - [**MySQL** data types](https://github.com/muhamed-hassan/foundation_relational_dbms/wiki/MySQL-Data-Types)
    - [Data manipulation language](https://en.wikipedia.org/wiki/Data_manipulation_language)
      - [INSERT INTO](https://en.wikipedia.org/wiki/Insert_(SQL))
      - [UPDATE](https://en.wikipedia.org/wiki/Update_(SQL))
      - [DELETE](https://en.wikipedia.org/wiki/Delete_(SQL))
      - Queries    
        - [SELECT](https://en.wikipedia.org/wiki/Select_(SQL))
          - Basic form is retrieving data from a single table:
            ```
              SELECT  <field_1>, <field_2>, .., <field_N>
              FROM    <table>;              
            ```
            - can include `WHERE <condition(s)>;` clause to filter the retrieved data based on certain condition(s)
            - can include [`GROUP BY`](https://en.wikipedia.org/wiki/Group_by_(SQL))` <field_X>;` clause to apply an [aggregate function](https://en.wikipedia.org/wiki/Aggregate_function) to a certain field
            - can include [`HAVING`](https://en.wikipedia.org/wiki/Having_(SQL))` <condition(s)>;` to filter the aggregated data by applying certain condition on the applied aggregate function
            - can include [`ORDER BY`](https://en.wikipedia.org/wiki/Order_by)` <field_X> ASC|DESC;` clause to sort the retrieved data ascending or descending based on the value of a certain field
            - can include [data limiting clause](https://github.com/muhamed-hassan/foundation_relational_dbms/wiki/Data-limiting)
          - [Example](https://github.com/muhamed-hassan/messaging-poc/wiki/data-aggregation-example)
        - Joins [Used when you want to retrieve data from more than one table with **certain relation** between them]
          - INNER JOIN
            - Basic form is retrieving some data from `] 2 - n [` tables:
             ```
               SELECT <field_1>, <field_2>, .., <field_x>
               FROM <table_1>
                 INNER JOIN <table_2> ON <table_1>.<fk-to-tbl-2_field> = <table_2>.<pk_field>
                 INNER JOIN <table_3> ON <table_1>.<fk-to-tbl-3_field> = <table_3>.<pk_field>
                 ..
                 [INNER JOIN <table_n> ON <table_1>.<fk-to-tbl-n_field> = <table_n>.<pk_field>];
             ```
  - What is the [analytics](https://en.wikipedia.org/wiki/Analytics)?

* Lesson 5
  - DDL
    - [Mapping to schema of a company](https://github.com/muhamed-hassan/foundation_relational_dbms/wiki/Mapping-to-schema-of-a-company)
    - [SQL Script](https://github.com/muhamed-hassan/foundation_relational_dbms/blob/master/scripts/ddl.sql)
  - DML
    - [SQL Script](https://github.com/muhamed-hassan/foundation_relational_dbms/blob/master/scripts/dml.sql)
      - [SELECT query](https://github.com/muhamed-hassan/foundation_relational_dbms/blob/master/scripts/select-query.png) 

![R1180068-1024x768](https://github.com/user-attachments/assets/24a3ce66-f4d8-4222-8e83-83151ad5ee86)

