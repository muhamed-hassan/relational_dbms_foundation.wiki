![2019-10-23-image-3-webp](https://github.com/user-attachments/assets/7c7b0131-ac61-4521-8494-6743b2ed83d3)

***

![Work process](https://github.com/user-attachments/assets/5f5f141e-955c-4b23-8546-94954892e11b)

***

# Actions on the data ( WRITE / READ ):

### WRITE: 

  * insert,

  * update,

  * delete

### READ:

  * select

***

Open lessons by order, then check the added links to start on.

[Check the references section](https://github.com/muhamed-hassan/foundation_relational_dbms/wiki#references) to get more information about the required topics.

Happy learning 😉

***

### Lessons:

* Lesson 1
  - [What is a relational database?](https://en.wikipedia.org/wiki/Relational_database)
  - What is [data](https://en.wikipedia.org/wiki/Data_(computer_science))?

* Lesson 2
  - [ERD](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model)
    - Entity (is a noun in a singular form)
      - [primary key](https://en.wikipedia.org/wiki/Primary_key)
        - represented by an oval that contains an underlined text
      - attributes
        - stored 
          - simple (represented by an oval)
            - as date of birth
          - composite (represented by an oval that has other connected smaller ovals which represent the sub-parts)
            - can be subdivided into smaller, simpler sub-parts. 
              - for example, address splits into street, city, and zip-code.
        - calculated (represented by a dashed oval) 
          - as current age that is based on the stored date of birth
    - Constraints
      - UNIQUE
      - NOT NULL | NULL
      - DEFAULT
    - Relationship
      - role
      - direction
      - [cardinality](https://en.wikipedia.org/wiki/Cardinality_(data_modeling))
        - 1 : m
        - m : n
  - [Normalization](https://en.wikipedia.org/wiki/Database_normalization)
  - [EERD](https://en.wikipedia.org/wiki/Enhanced_entity%E2%80%93relationship_model)

* Lesson 3
    - [ERD mapping to schema](https://en.wikipedia.org/wiki/Database_schema)
      - Mapping guide
        - Entity -> [table](https://en.wikipedia.org/wiki/Table_(database))
          - primary key -> [primary key](https://en.wikipedia.org/wiki/Primary_key)
          - **stored** attributes -> columns along with its data type
          - **calculated** attributes -> are computed during the runtime of the developed software later
        - Relationship 
          - 1 : m -> [foreign key](https://en.wikipedia.org/wiki/Foreign_key) from the many side that refers to the primary key of the one side.
          - m : n -> make a bridge table that have [foreign key](https://en.wikipedia.org/wiki/Foreign_key)s that refer to the primary keys of the contributor entities in the many-to-many relationship. Note that you have to create a primary key for that bridge table as well.

* Lesson 4
  - [SQL](https://en.wikipedia.org/wiki/SQL)
    - [DDL](https://en.wikipedia.org/wiki/Data_definition_language)
      - [**MySQL** data types](https://github.com/muhamed-hassan/foundation_relational_dbms/wiki/MySQL-Data-Types)
    - [DML](https://en.wikipedia.org/wiki/Data_manipulation_language)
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
                 INNER JOIN <table_n> ON <table_1>.<fk-to-tbl-n_field> = <table_n>.<pk_field>;
             ```
  - What is the [analytics](https://en.wikipedia.org/wiki/Analytics)?

* [Full example](https://github.com/muhamed-hassan/relational_dbms_foundation/wiki/Full-example)

***

![R1180068-1024x768](https://github.com/user-attachments/assets/24a3ce66-f4d8-4222-8e83-83151ad5ee86)

