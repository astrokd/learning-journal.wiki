# Advanced Mongo/Mongoose
[https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-04/DISCUSSION.md](https://github.com/codefellows/seattle-javascript-401d34/blob/master/class-04/DISCUSSION.md)

**Read**

[In Memory Database Testing (Blog Article)](https://dev.to/paulasantamaria/testing-node-js-mongoose-with-an-in-memory-database-32np)

In memory testing allows you spin up a mongodb DB in memory to run a test.

- Pros
  - Like a regular database no need to have a mock DB running
  - faster development, no mocks
  - more reliable tests, no mocks that might be not up to date
  - Easier to build tests
- Cons
  - in memory db needs to be seeded
  - more memory usage
  - tests take longer

[The Repository Design Pattern](https://cubettech.com/resources/blog/introduction-to-repository-design-pattern/)

> In Software Engineering a design pattern is a reusable solution to a general problem occurring in a given context in software design...

> A Repository pattern is a kind of container where data access logic is stored.

The pattern allows business logic to access the data whit have or needing knowledge of the data source.

**Skim**

[mongo memory server](https://www.npmjs.com/package/mongodb-memory-server)

[supergoose](https://www.npmjs.com/package/@code-fellows/supergoose)

Supergoose looks like it handles starting and stopping a mongdb for testing