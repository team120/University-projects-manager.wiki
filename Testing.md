## Integration Tests
Located in **test/api** folder  
**Supertest** and **Jest** are used  
Steps in every integration test:
1. **Before:** spin up an in-memory test db (**SQLite**) and seed it by running some migrations
1. Make a request to the api using supertest's optimized test environment and make some relevant assertions
1. **After:** close DB connection, so it's automatically deleted as every in-memory db