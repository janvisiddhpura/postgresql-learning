### Introduction to Database:

- A database is a structured collection of data that is organized and stored for efficient retrieval, management, and manipulation of information.

### Types:

- Relational Database: to store data in tabular manner e.g., MySQL, Oracle
- NoSQL Database: to store the semi-structured or unstructured data e.g., MongoDB
- Document Database: to stored the different document type (JSON, XML) of data
- Graph Database: represents the relationship between different objects, different classes
- Columnar Database: to store the data in the column format
- Object Oriented Database: some colllection of data referred as an objects. 

### Introduction to PostgreSQL:

- Object oriented RDBMS
- Open-souce
- Uses SQL query language
- Use case = financial & health care appliation
- Data type: From primitives (int, real, varchar), structured to document (XML, JSON) and geometry-based data types
- Data Integrity: From UNIQUE, NOT NULL, keys to explicit locks

### Historic Improvements:

- previously known as ingres (1986)
- PostgreSQL (1996)
- Major releases versions(2000) -> 7.0; 14th Sept, 2023 -> 16.0; 2026 -> 19.0 

### Features of PostgreSQL:

- supports multiple languages
- open-source
- extensible
- highly reliable and secure
 
### Installation Guide:

- Install from official page
- download installer
- install the database
- select the passowrd, port no, plugin to install  

### For Windows Installation:

- Go to https://www.postgresql.org/download/windows/
- Select Download the Installer (https://www.enterprisedb.com/downloads/postgres-postgresql-downloads)
- Select version to download
- Once downloaded, install it:
- Enter password to use it everytime login
- Default is 5432, enter different if it is already used in the system
- Check the currently active ports:
1. Windows + R
2. Enter resmon
3. Select Network
4. Checkout inside Listening Ports tab
- Leave default as it is in Locale option
- Click Next to complete installation

### Working on RDBMS using PostgreSQL

1. SQL Shell = initially best to remember the commands
2. PgAdmin = faster than shell

### 1. SQL Shell

- open shell
- press Enter until password which is need to be written
- to check the version: Select Version();

### Basic Commands:

- Select
- Drop
- Create
- Insert
- Update

### Clauses:

- Where
- Order by
- Is null
- Offset
- Fetch
- Like

### Queries:

- to see already exists dbs: \l

#### Basic commands

- create single db: Create database database_name;
- access database: /c database_name
- create the table: create table table_name(column_name datatyep(size),..); [e.g., create table Employee(emp_id int, emp_name varchar(30), emp_address varchar(40), salary real);]
### Capital 'C' while db creation, Small 'c' while table creation

### 2. pgAdmin

- Goto Start > pgAdmin
- Enter password while entering on server
- can refresh db in the left pane
- db > Schemas > public > Table > Right click > Create table > enter table_name > Tap Columns > Add columns, datatype, length, primary key, not_null, etc.
- Right click on the databse > select Query Tool > Inside Query window
- delete the table: drop table table_name;
- insert values irrespective of data types: insert into table_name(column_name1, column_name2,..) values(value1, value2, ...);
- get all values: select * from table_name;
- delete row: delete from table_name where column_name = value;
- update value: update table_name set column_name = value where column_name = value;

#### Clauses

- where: select * from table_name where any_condition;
- order by: select * from table_name order by column_name desc;
- limit: select * from table_name order by column_name desc limit 3;
- offset (leave the rows and displays the result): select * from table_name order by column_name desc offset 2;
- is null: select * from table_name where column_name is null;
- fetch: select * from table_name order by column_name desc fetch first 3 rows only;
- like (selective rows e.g., starts with A): select * from table_name where column_name like 'A%'

### Advanced concepts:

##### Aggregate functions:

- minimum salary: select min(salary) as new_column_name from table_name; 
- average salary: select avg(salary) as new_column_name from table_name;
- mod of number: select mod(64, 10); => 4
- square root: select sqrt(64) => 8