# Reading and Writing to a Database

## Setup

Install SQLite using the npm command. You may use the WebStorm terminal for this.

`npm install sqlite3 --save`

In the _node_modules_ folder of your project, you should see a _sqlite3_ folder.

## Designing the Database

Lets design an app that lists members in UH Makers. To make the app, we'll need to design a database. Our database will have a _members_ table with test data as shown below:

### members

| id | name | email |
| - | - | - |
| 1| Clark | clark@uh.edu |
| 2 | Goku | goku@uh.edu |
| 3 | Saitama | saitama@uh.edu |

## Creating the Database

Lets create a [module](https://nodejs.org/api/modules.html) that has functions for creating and managing the database. The module will mainly manage the _members_ table. If we extend the database with new tables, we want to create new modules to manage those tables. This implements [separation of concerns](https://en.wikipedia.org/wiki/Separation_of_concerns). Modules that interact with the database are called Database Access Objects (DAO).

Create a file called _MembersDao.js_ in the root of the project folder with the following lines:

```js
let sqlite3 = require("sqlite3");
let dbFilePath = "db.sqlite";
let db = null;

module.exports.createDatabase = function() {
    db = new sqlite3.Database(dbFilePath, (err) => {
        if (err) {
            console.log('Could not connect to database', err)
        } else {
            console.log('Connected to database')
        }
    })
};

module.exports.createTable = function() {
    let sql = `
    CREATE TABLE IF NOT EXISTS members (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT)`;
};

module.exports.createDatabase();
module.exports.createTable();
```

In this file we create two functions called _createDatabase_ and _createTable_. We assign these functions to a magic variable called _module.exports_. Using _module.exports_ in your code only makes sense if you're designing the file to be a Node.js module. This is what we are doing. Functions and properties you assign to _module.exports_ are accessible to code that [require](https://nodejs.org/en/knowledge/getting-started/what-is-require/) your module. Functions and properties not assigned to _module.exports_ are only accessible to code inside the module - like the _sqlite3_, _dbFilePath_, and _db_ properties above.

We use the _sqlite3.Database_ function to connect to the database. The function takes our _dbFilePath_ and an optional error handling function as parameters. The _sqlite3.Database_ stores the database connection in _db_.

The lines

```js
module.exports.createDatabase();
module.exports.createTable();
```

automatically call _createDatabase_ and _createTable_ when our module is loaded.