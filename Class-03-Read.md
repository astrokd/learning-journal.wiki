# Data Modeling & NoSQL Databases

[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-03/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-03/DISCUSSION.md)

# Data Modeling & NoSQL Databases

### To boost software readability and maintainability it is important to follow several practices;
1. Numbers should be used when the data could support arithmetic operations. 
2. Arrays should be used to bundle multiple pieces of like data.
3. Boolean values should be used when the data can have only two states.
4. Strings should be used when the data is representing a natural language. 
5. Arrays should be used to bundle multiple pieces of like data. 
6. Objects should be used to bundle multiple pieces of different data.

## CRUD operations
- **CREATE**: Add to data store
- **READ**: Retrieve from data store
- **UPDATE**: Edit data in data store
- **Delete**: Remove data in data store

## Databases

### SQL
Are **Relational** databases, storing data in tables linked by keys.  Great for tabular data.

#### NoSQL
Are base on **Document Storage** and information is stored in **one record**.  Data is like an object.  Data stored this way is flexible and unstructured and can be accessed fast.

## Mongo DB Client, command line interface
- Accessing CLI: `mongo`
- Getting: `help`
- Show current DBs: `show dbs`
- access a DB: `use <db_name>
- find objects in db: `db.<db_name>.find()




